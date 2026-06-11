# Research: sources/bpf-next/net/netfilter/nf_conntrack_proto_icmpv6.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_icmpv6.c`
- Purpose: ICMPv6 tuple extraction, inversion, timeout refresh, error handling, and special redirect/ND control-flow treatment.
- Important symbols/config: `icmpv6_pkt_to_tuple()`, `nf_conntrack_invert_icmpv6_tuple()`, `nf_conntrack_icmpv6_packet()`, `nf_conntrack_icmpv6_redirect()`, `nf_conntrack_icmpv6_error()`, and ICMPv6 netlink/timeout helpers.
- Dependencies/integration: uses IPv6 checksum helpers, IPv6 address/hop-limit validation, shared `nf_conntrack_inet_error()` logic, and per-net timeout storage through `nf_icmpv6_pernet()`.
- Risks/study notes: some ND/MLD message types are marked `IP_CT_UNTRACKED` instead of becoming normal conntracks. Redirect validation is strict: hop limit must be `255` and source must be link-local. Visible oddity worth verifying: the ICMPv6 l4proto uses ICMPv6-specific timeout handlers but sets `.nlattr_max = CTA_TIMEOUT_ICMP_MAX`.
