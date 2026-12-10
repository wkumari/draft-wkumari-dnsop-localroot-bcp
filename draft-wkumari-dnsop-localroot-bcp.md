---
title: "Populating resolvers with the root zone"
abbrev: "LocalRoot"
category: std

docname: draft-wkumari-dnsop-localroot-bcp-latest
submissiontype: IETF
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - DNS
 - DNSSEC
 - zone cut
 - delegation
 - referral
updates: RFC8806
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "https://github.com/wkumari/draft-wkumari-dnsop-localroot-bcp"
  latest: "https://wkumari.github.io/draft-wkumari-dnsop-localroot-bcp/draft-wkumari-dnsop-localroot-bcp.html"

author:
  -
    fullname: Warren Kumari
    organization: Google, Inc.
    email: warren@kumari.net
  -
    fullname: Wes Hardaker
    organization: USC/ISI and Google, Inc.
    email: ietf@hardakers.net
  -
    ins: J. Reid
    name: Jim Reid
    org: RTFM llp
    street: St Andrews House
    city: 382 Hillington Road, Glasgow Scotland
    code: G51 4BL
    country: UK
    email: jim@rfc1035.com
  -
    ins: G. Huston
    fullname: Geoff Huston
    organization: APNIC
    email: gih@apnic.net
    street: 6 Cordelia St
    city: South Brisbane
    code: QLD 4101
    country: Australia

normative:
  BCP237:
  RFC1982:  # SOA math
  RFC4033:  # DNSSEC
  RFC7314:
  RFC8198:
  RFC8499:
  RFC8806:
  RFC8976:

informative:
  RFC2826:  # IANA global unique DNS root
  RFC5936:  # DNS Zone Transfer
  RFC7766:  # DNS Transport over TCP
  RFC9156:  # QNAME Minimisation
  RFC9110:  # HTTP Semantics and Methods

  BIND-MIRROR:
    title: "BIND 9 Mirror Zones"
    target: <https://bind9.readthedocs.io/en/stable/reference.html#namedconf-statement-type%20mirror>
  UNBOUND-AUTH-ZONE:
    title: "Unbound Auth Zone"
    target: <https://nlnetlabs.nl/documentation/unbound>
  KNOT-PREFILL:
    title: "Knot Resolver Prefill"
    target: <https://knot-resolver.readthedocs.io/en/stable/modules-prefill.html>
  QNAMEMIN:
    title: DNS Query Privacy
    target: <https://www.potaroo.net/ispcol/2019-08/qmin.html>
  LOCALROOTPRIVACY:
    title: Analyzing and mitigating privacy with the DNS root service
    target: <http://ant.isi.edu/~hardaker/papers/2018-02-ndss-analyzing-root-privacy.pdf>
  CACHEME:
    title: "Cache Me If You Can: Effects of DNS Time-to-Live"
    target: <https://dl.acm.org/doi/10.1145/3355369.3355568>
    author:
      -
        name: Giovane Moura
      -
        name: John Heidemann
      -
        name: Ricardo de O. Schmidt
      -
        name: Wes Hardaker
    seriesinfo:
      ACM: 2019 Internet Measurement Conference
      DOI: 10.1145/3355369.3355568
  draft-hardaker-dnsop-dns-xfr-scheme:
    title: The DNS XFR URI Schemes
    target: https://datatracker.ietf.org/doc/draft-hardaker-dnsop-dns-xfr-scheme/
  draft-hardaker-dnsop-root-zone-pub-list-guidelines:
    title: Guidelines for IANA DNS Root Zone Publication List Providers
    target: https://datatracker.ietf.org/doc/draft-hardaker-dnsop-root-zone-pub-list-guidelines
  draft-hardaker-dnsop-iana-root-zone-publication-points:
    title: A format for publishing a list of sources of IANA root zone data
    target: https://datatracker.ietf.org/doc/draft-hardaker-dnsop-iana-root-zone-publication-points
  NOROOTS:
    title: On Eliminating Root Nameservers from the DNS
    target: https://www.icir.org/mallman/pubs/All19b/All19b.pdf
  DNEROOTNAMES:
    title: NoError vs NxDomain by-week
    target: https://rssac002.root-servers.org/rcode_0_v_3.html
  RSSAC055:
    title: Principles Guiding the Operation of the Public Root Server System
    target: https://itp.cdn.icann.org/en/files/root-server-system-advisory-committee-rssac-publications/rssac-055-07jul21-en.pdf
  Locally-Served:
    title: IANA Locally-Served DNS Zones Registry
    target: https://www.iana.org/assignments/locally-served-dns-zones/locally-served-dns-zones.xhtml
  DITL-BIAS:
    title: "DNS-OARC 46: Estimation on the Root DITL Dataset"
    target: https://indico.dns-oarc.net/event/56/contributions/1207/attachments/1160/2507/ditldataset-20260514.pdf

--- abstract

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

DNS recursive resolver operators need to provide the best service
possible for their users, which includes providing an operationally
robust and privacy protecting service.  Challenges to these deployment
goals include difficulty of getting responses from the root servers
(such as during a network attack), longer-than-desired round-trip
times to the closest DNS root server, and privacy issues relating to
queries sent to the DNS root servers.  Resolvers can solve all of
these issues by simply serving an already cached a copy of the full
root zone.

This document shows how resolvers can fetch, cache and maintain a copy
of the root zone, how to detect if the contents becomes stale, and
procedures for handling error conditions.

{ Editor note: This document contains a FAQ section. It will help answer
questions about why this document is not a BCP but still has BCP in the name,
how and why this document differs from RFC8806, etc etc etc.  The FAQ section
is intended to be removed before publication. }

--- middle

# Introduction

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

DNS recursive resolvers have to provide responses to all queries from
their clients, even those for domain names that do not exist.  For
each queried name that is within a top-level domain (TLD) that is not
in the recursive resolver's cache, the resolver must send a query to a
DNS root server to get the information for that TLD or to find out that
the TLD does not exist.  Many of the queries to root servers get
answers that are referrals to other servers.  But, research shows that
the vast majority of queries going to the root are for names that do
not exist in the DNS root zone {{DNEROOTNAMES}}.  Regardless of whether
the queries get positive or negative answers, there are privacy
implications related to the eavesdropping of these queries as they are
being transmitted to the DNS root servers.

## Local Caching of Root Server Data {#goals}

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

Caching the IANA root zone data locally, commonly referred to as
running a "LocalRoot" instance, provides a method for the operator of
a recursive resolver to use a complete copy of the IANA root zone
locally instead of sending requests to the Root Server System (RSS).
This goal can be implemented using a number of different techniques,
including as described in this document.  However, the net effect will
be the same: few, if any, queries should be sent to the actual RSS.

Implementation techniques are documented herein for achieving
LocalRoot functionality (see {{functionality}}).  At a high level,
this involves a LocalRoot implementation pre-fetching the root zone at
regular intervals and populating its resolver's cache with
information, or by running an authoritative server in parallel that
acts as a local, authoritative root server for its associated resolver.
Other mechanisms for implementing LocalRoot functionality MAY be used.
To a client, the net effect of using any technique should be nearly
indistinguishable to that of a non-Localroot resolver.

Note that enabling LocalRoot functionality in a resolver should have
little effect on improving resolver speed to its stub resolver clients
for queries under Top Level Domains (TLDs), as the TTL for most TLDs
is long-lived (two days in the current root zone). Thus, most TLD
nameserver and address records are typically already in a resolver's
cache.  Negative answers from the root servers are also cached in a
similar fashion, though potentially for a shorter time based on the
SOA negative cache timing (one day in the current root zone).

Also note that a different approach to partially mitigating some of
the privacy problems that a LocalRoot enabled resolver solves can be
achieved using the "Aggressive Use of DNSSEC-Validated Cache"
{{RFC8198}} functionality.

This document obsoletes {{RFC8806}}.

# Conventions and Definitions {#definitions}

{::boilerplate bcp14-tagged}

## Terminology used in this document

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

Readers are expected to be familiar with the terminology defined in
{{RFC8499}}.  In addition, the following terminology will be used in
this document:

* IANA root zone: the Internet's globally unique DNS root zone as
  published by IANA {{RFC2826}}.  This is the same source of root zone
  data used by the Root Server Operators {{RSSAC055}}. {{RFC8499}}
  describes the same root zone as "The zone of a DNS-based tree whose
  apex is the zero-length label.  Sometimes also called 'the DNS
  root'."

* IANA root zone data: the complete set of records that makes up the
  IANA root zone.

* A LocalRoot enabled resolver: a recursive resolver that makes use of
  a local copy of the IANA root zone data while performing its DNS
  resolution process.

* A LocalRoot implementation: the software or system of software
  responsible for implementing the functionality described in this
  specification. A LocalRoot implementation may be implemented as a
  singular component within a recursive resolver or within multiple
  components operating in coordination.  Implementations may also vary
  significantly in how these tasks are performed, ranging from static
  configuration to more active systems.  We refer to this entire
  system, regardless of implementation style, as a "LocalRoot
  implementation".

# Components of a LocalRoot enabled resolver {#functionality}

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

To implement the goals described in {{goals}} and meet the
requirements described in {{requirements}}, a LocalRoot enabled
resolver will need to perform three fundamental tasks:

1. Identify locations from where IANA root zone data can be obtained
   ({{root-zone-sources}}).
2. Download and refresh the IANA root zone data from one of the
   publication points ({{protocol-steps}}).
3. Integrating and serving the IANA root zone data while performing DNS
   resolutions ({{integrating-root-zone-data}}).

Implementing these tasks entirely alleviates the need for sending any (other)
DNS requests to the RSS.

Each of these tasks are described in greater detail in the subsections below.

## Identifying locations from where IANA root zone data can be obtained {#root-zone-sources}

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

For a LocalRoot enabled resolver to serve up to date data, an
implementation must be able to fetch the contents of the entire IANA
root zone on a regular basis from at least one publication source.
Implementations can find sources of IANA root zone data in a number of
ways, including, but not limited to:

1. An operationally configured list of sources (for example a
   file of URLs) that can be used to fetch a copy of the IANA root
   zone.
2. A list of sources distributed with the resolver software itself,
   (akin to how the root hints file is distributed with many resolvers
   today).
3. Downloading a list of available sources from IANA.  The mechanism
   and list format for doing so is described in
   {{draft-hardaker-dnsop-iana-root-zone-publication-points}}, which
   asks IANA to aggregate, publish and maintain a list of IANA DNS
   root zone sources at *TBD-URL* Guidance to IANA (or for other
   entities wishing to collect and redistribute a list of sources) for
   how to collect and maintain a list of IANA root zone data publication
   sources is also discussed separately in
   {{draft-hardaker-dnsop-root-zone-pub-list-guidelines}}.


## Downloading and refreshing IANA root zone data {#protocol-steps}

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

Once a list of available publication points of IANA root zone data
is configured or obtained, a LocalRoot implementation MAY
use the following steps to obtain and maintain an up to date copy of
the IANA root zone data. Note that as long as the desired effect of
performing normal DNS resolution remains stable when combined with
LocalRoot functionality, other implementation strategies may be used.

If a local copy of the IANA root zone data is unavailable for use in
DNS resolution at any point in these steps, resolvers SHOULD fall back
to performing DNS resolution by issuing queries directly to the RSS
instead.  If a resolver is unable to do so, it MUST respond to client
requests with a SERVFAIL response code.

1. A LocalRoot implementation SHOULD use a list of root zone sources
   identified in {{root-zone-sources}} for obtaining a copy of the
   IANA root zone.

2. A LocalRoot implementation SHOULD select one of the available
   sources from step 1, and from it retrieve a current copy of the
   IANA root zone.  Resolvers SHOULD prioritize sources that can be
   fetched the most efficiently.  For example, when supported, https
   sources should be preferred as it allows for compression
   negotiation as well as the use of low-cost, well-distributed
   Content Delivery Networks (CDNs).

   When sending requests to a source of IANA root zone data, the
   resolver SHOULD minimize its impact on the source by querying at a
   rate no faster than specified by the SOA refresh timer and SHOULD
   use data freshness protocol checks instead of downloading the
   entire contents at each refresh (example checks include the HEAD
   method {{RFC9110}} when using HTTP(s) or by querying the root
   zone's SOA over DNS first when using AXFR, IXFR or XoT).  Once
   fetched, an implementation MUST NOT make use of the obtained IANA
   root zone data with a SOA serial number older than any previously
   obtained copy {{RFC1982}}.

3. If the LocalRoot implementation fails to retrieve the IANA root
  zone data in step 2, or the SOA serial number is deemed to be
  older than the already cached data, then it SHOULD attempt to
  retrieve the IANA root zone data from another source. If the
  LocalRoot implementation has exhausted the list of
  sources, it SHOULD stop attempting to download the IANA root zone
  data and SHOULD wait one SOA RETRY interval before retrying
  sources.

1. After successfully downloading a copy of the IANA root zone, the
   LocalRoot implementation MUST verify the contents of the IANA root
   zone data using the ZONEMD {{RFC8976}} record contained within it.
   Note that this REQUIRES verification of the ZONEMD record using
   DNSSEC {{BCP237}} with the configured IANA root zone trust anchor.
   The contents of the fetched zone MUST NOT be used until after
   ZONEMD verification, including its DNSSEC verification, is complete
  and successful.  Once the IANA root zone data is verified,
   the LocalRoot implementation can begin LocalRoot enabled DNS
   resolution, potentially using the steps defined in
   {{integrating-root-zone-data}}.

1. The resolver MUST check at least one of the sources in step 1 at a
   regular interval to identify when a new copy of the IANA root zone
   data is available.  This frequency MAY be configurable and SHOULD
  default to the IANA root zone's current SOA refresh value. When a
  resolver detects that a new copy of the IANA root zone data is
   available, the resolver SHOULD start at step 2 to obtain a new copy
   of the IANA root zone data.  Resolvers MAY check multiple sources
   to ensure one source has not fallen significantly behind in its
   copy of the IANA root zone.

## Integrating and serving the IANA root zone data during resolution {#integrating-root-zone-data}

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

Any mechanism a LocalRoot implementation uses to integrate the IANA
root zone data obtained in {{protocol-steps}} to perform DNS resolution
tasks is sufficient if it is virtually indistinguishable to the DNS
resolver's clients.  Three example implementation strategies are included
below.

### Pre-caching the IANA root zone data

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

Once the IANA root zone data has been collected and verified as complete
and correct ({{protocol-steps}}), a resolver MAY simply update its
cache with the newly obtained records.  Note that it is RECOMMENDED
that such implementations also perform aggressive DNSSEC caching
{{RFC8198}}, otherwise significant traffic will still be sent to the
Root Server System.

### Running a local authoritative copy of the IANA root zone in parallel

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

{{RFC8806}} described an implementation mechanism where a copy of the
IANA root zone could be run in an authoritative server running in
parallel to the recursive resolver.  The recursive resolver could then
be configured to simply point at this parallel server for obtaining
data related to the IANA root zone instead of the RSS itself.

Note that {{RFC8806}} required that the parallel server be running on
a loopback address, but this specification removes that requirement.
Instead, implementations MAY run the parallel service on any service
address it can legitimately use.  However, such a server MUST NOT use
an address of one of the official root server addresses in the root
zone.

### Zone loaded and served by Recursive Resolvers

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

Recursive resolvers may load authoritative zones to be used when constructing
query responses to clients, for example to serve the {{Locally-Served}} zones.
This approach is taken by the BIND 9 Mirror Zones {{BIND-MIRROR}} feature, and
the zone is updated using normal secondary zone update processing.

# LocalRoot enabled resolver requirements {#requirements}

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

The following requirements are to be followed when creating and/or
deploying a LocalRoot implementation:

- A LocalRoot implementation MUST have a configured DNSSEC trust
  anchor using an up-to-date copy of the public part of the Key Signing
  Key (KSK) {{RFC4033}}.

- A LocalRoot implementation MUST retrieve or be provisioned with a
  copy of the entire current IANA root zone (including all DNSSEC-related
  records) (see {{protocol-steps}}).

- A LocalRoot implementation MUST validate the contents of the IANA root zone
  using ZONEMD {{RFC8976}}, and MUST check the validity of the ZONEMD record
  using DNSSEC.

- A LocalRoot implementation MUST use and serve records from the IANA root
  zone without modification.

- A LocalRoot enabled resolver SHALL return identical answers about
  the IANA root, or any other part of the DNS, as if it would if it
  were not operating as a LocalRoot enabled resolver.

- A LocalRoot implementation SHOULD be able to fall back to querying the
  authoritative RSS servers whenever the local copy of the IANA root zone
  data is unavailable or has been deemed stale (see {{protocol-steps}}).

- A LocalRoot implementation MUST have an upper time limit beyond
  which if a new copy of the IANA root zone data is not available it
  will revert to sending regular DNS queries to the RSS for performing
  DNS resolutions on behalf of its clients.  This upper limit value
  MAY be configurable and SHOULD default to the root zone's current
  SOA expiry value.  It MUST NOT be longer than the IANA root zone's
  current SOA expiry value.  Once the LocalRoot implementation's copy
  of the IANA root zone has been successfully refreshed and is no
  longer considered expired, the resolver may resume LocalRoot enabled
  resolution operations.

- A LocalRoot implementation MUST revert to using regular DNS for
  querying the root servers when the downloaded zone contains RRTYPEs
  or cryptographic algorithm types it does not understand.

- A LocalRoot implementation SHOULD use the EDNS EXPIRE Option {{RFC7314}}.


# Security Considerations

**NOTE: This document was adopted by DNSOP, and the repo has moved to
[https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot](https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-localroot)**

There are areas of potential concern that are mitigated to some extent
by using this mechanism.

## IANA root zone data security

Secure DNS verification of an obtained copy of the IANA root zone is
possible because of the use of the RSS's ZONEMD {{RFC8976}} record.
This allows for the entire zone to be fetched and subsequently
verified before being used within recursive resolvers.
DNSSEC provides the same assurance for individual signed resource
records sourced from the IANA root zone, including of the ZONEMD record
itself.

## Leakage of potentially sensitive information

One privacy concern with the use of DNS is the leakage of potentially
sensitive information that may be contained in the query name used in
DNS queries. Most root servers (except b.root-servers.net) do not
currently support queries over encrypted transports, resulting in
query names that are visible to on-the-wire eavesdroppers, and may
also be held in any operational logs maintained by root server
operators. Such concerns may be mitigated by Query Name Minimization
{{RFC9156}}, but common implementations of this mechanism appear to
only minimize query names of four or fewer labels, and the uptake rate
of query name minimization appears to be quite low
{{QNAMEMIN}}. Furthermore, even with Query Name Minimization, queries
for non-existent names (generated from keyword searches and
mis-configurations) can cause additional privacy leaks.  {{RFC8806}}
eliminates the need for the resolver to perform specific queries to
any root nameserver, and obviates any such consideration of query name
leakage {{LOCALROOTPRIVACY}}.

## Local resiliency of the DNS

Another issue solved with LocalRoot is that when information is always
available locally, usage of it is no longer subject to DDoS attacks
against dependent networks and remote servers.  By having the answers
effectively permanently in cache, no queries to the upstream service
provider (such as root servers) are needed since LocalRoot enabled
resolvers effectively always have a cached set of data that is
considered fresh longer than the typical TTL records within the zone
{{CACHEME}} {{LOCALROOTPRIVACY}}.


# IANA Considerations

This document contains no requests to IANA, although its companion
documents do.

--- back


# Acknowledgments
{:numbered="false"}

The authors have discussed this idea with many people, and have likely
forgotten to acknowledge and credit many of them. If we discussed this with
you, and you are not listed, please please let us know and we'll add you.

This work has been founded upon previous documents.  Most importantly,
{{RFC8806}}, authored by Warren Kumari and Paul Hoffman, and "On
Eliminating Root Nameservers from the DNS" {{NOROOTS}} by Mark Allman.

The authors would like to thank Joe Abley, Vint Cerf, John Crain,
Marco Davids, Tatuya Jinmei, Peter Koch, Matt Larson, Florian Obser, Swapneel
Patnekar, Puneet Sood, Robert Story, Ondrej Sury, Suzanne Woolf, and
many many others for their comments, suggestions and input to both
past and current versions of this document.

In addition, one of the authors would like to once again thank the
bands "Infected Mushroom", "Kraftwerk", and "deadmau5" for providing
the soundtrack to which this was written.  Another author recently
discovered the band "Trampled by Turtles" while working on this
document and is submitting it as a nomination for the
best-band-name-ever award.

# History of the LocalRoot concept
{:numbered="false"}

Note: DNSOP needs to discuss whether to publish this as a BCP or as a
proposed standard.  Currently this is listed as STD track based on a
number of preliminary conversations the authors had with both
operators and IETF participants.

{{RFC8806}} is an Informational document that describes a mechanism
that resolver operators can use to improve the performance,
reliability, and privacy of their resolvers.  This document concludes
the concept of {{RFC8806}} was a success, but that actual
implementation of it has varied according to the needs of various code
bases and operational environments.  Thus, this document houses many
of the original concepts of {{RFC8806}} but is largely a complete
rewrite to match modern expectations based on recent implementation
and deployment experiences.

This document differs in a number of critical ways (TBD: this list is
incomplete):

1. promotes the behavior in {{RFC8806}} to be either a Proposed
   standard or a Best Current Practice, depending on what the WG
   decides.
2. RECOMMENDS that resolver implementations provide a simple configuration
   option to enable or disable functionality, and
3. RECOMMENDS that resolver implementations enable this behavior by default, and
4. REQUIRES that {{RFC8976}} be used to validate the IANA root zone information
   before loading it.
5. Adds a mechanism for priming the list of places for fetching root zone data.
6. Adds protocol steps for ensuring resolution stability and resiliency.

## An important change from RFC8806
{:numbered="false"}

{{RFC8806}} Section 2 (Requirements) states that:

  > The system MUST be able to run an authoritative service for the
  > root zone on the same host.  The authoritative root service MUST
  > only respond to queries from the same host.  One way to assure not
  > responding to queries from other hosts is to run an authoritative
  > server for the root that responds only on one of the loopback
  > addresses (that is, an address in the range 127/8 for IPv4 or ::1
  > in IPv6).  Another method is to have the resolver software also
  > act as an authoritative server for the root zone, but only for
  > answering queries from itself.

This document relaxes this requirement. Resolver implementations can
achieve the desired behavior of directly serving the contents of the
root zone via multiple implementation choices, beyond those listed in
{{RFC8806}}.  This can include the implementation guidance described
in RFC8806, but this document allows for implementations to select any
mechanism for fetching and re-distributing the contents of the root
zone on their resolver service addresses as long as the other
requirements specified in this document are still followed (see
{{requirements}}).

For example, an implementation can simply "prefill" the resolver's
cache with the current contents of the root zone. As the resulting
behavior is (essentially) indistinguishable from the mechanism defined
in RFC8806, this is viewed as being an acceptable implementation
decision.

# Frequently Asked Questions (FAQ)
{:numbered="false"}
**NOTE:** This section to be removed before publication. It
is here to help answer questions that have been raised during the development
of this document, and to help clarify the intent of the document. It is intentionally written in a more informal style than the rest of the document... well, this isn't strictly true - it's not intentionally less formal, it's just that I really didn't want to bother making it more formal :-)

## Why is this a BCP and not a Proposed Standard?!
{:numbered="false"}
It's not. We initially thought it should be a BCP, but
discussions with the WG quickly convinced us that resolver operators should be
able to make the decision themselves. The draft name
(draft-wkumari-dnsop-localroot-bcp) does currently contain "bcp", but when this
is adopted we plan on changing the name to "draft-ietf-dnsop-localroot" (or
similar). We don't want to change it now, as that would just confuse
things further (like the DT "Search Email Archives" functionality, etc.)

## Does this document require new functionality in resolvers?
{:numbered="false"}
No. Almost all resolvers already implement the concepts described in this
draft. For example, BIND 9 has a "mirror" zone type {{BIND-MIRROR}}, Unbound
has an "auth-zone" type {{UNBOUND-AUTH-ZONE}}, and Knot Resolver has a
"prefill" module {{KNOT-PREFILL}}.

Our goal with this document was to better describe the differences in
existing implementations by defining the expected behavior of a
LocalRoot implementation, rather than by being explicit in how
software must be implemented.

This document also contains additional functionality that resolver
implementations may choose to implement
(draft-hardaker-dnsop-iana-root-zone-publication-points), but this is simply
optional enhancements, and not a requirement.

## So, isn't this just RFC 8806?!
{:numbered="false"}
No. Many resolvers already implement the behavior
described in {{RFC8806}}, but are not strictly compliant with
{{RFC8806}}. Hence, the reason for restating the goals into expected
behavior rather than specifying a required, exact implementation.

Specifically, {{RFC8806}} states that the resolver must run an
authoritative service for the root zone on the same host, and that the
authoritative root service must only respond to queries from the same
host. Most resolvers do not implement the LocalRoot features this way,
and instead implement a "prefill" of the resolver's cache, or act more
like a secondary. This document describes the behavior that
implementations should strive to meet, not the implementation details
themselves.

## Loss of measurement data / the ability of researchers to measure the root server system
{:numbered="false"}
This is a concern that has been raised by some researchers - if resolvers
implement LocalRoot functionality, they won't show up in the DITL data, as they
are not querying the root servers. Yes, this is completely true - whenever you
increase the privacy of a system, you reduce the amount of information that
leaks from that system.

The authors note that this issue already affects the DITL data, as
many resolvers already implement LocalRoot functionality (or similar)
and many operators have deployed those features, and thus do not query
the root servers. In addition, the DITL data is already missing a
sizable amount of the queries - see Kazunori Fujiwara's presentation
from DNS-OARC 46 (Edinburgh): {{DITL-BIAS}}.

Furthermore, the DITL data, while useful and fascinating, only provides a very
narrow view of the DNS: it only shows queries that are sent to the root
servers, and does not show queries that are sent to other servers (such as
TLDs, or authoritative servers for other zones), doesn't account for caching,
etc.

