# Research: sources/bpf-next/net/ipv6/mip6.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/mip6.c`
Purpose: Mobile IPv6 support built on XFRM route-optimization headers and Mobility Header validation.

Important symbols/configuration: `mip6_mh_filter` validates MH length/proto and reports ICMP parameter problems; `mip6_destopt_*` implements Home Address destination option insertion/validation/reject reporting; `mip6_rthdr_*` implements Routing Header Type 2 insertion/validation; `mip6_report_rl_allow` rate-limits kernel mobility reports; two `xfrm_type` registrations expose `IPPROTO_DSTOPTS` and `IPPROTO_ROUTING` in `XFRM_MODE_ROUTEOPTIMIZATION`.

Dependencies: rawv6 MH filter registration, XFRM state/type APIs, ICMPv6, IPv6 option/routing header layouts, per-packet flow descriptors, and `km_report`.

Integration role: plugs Mobile IPv6 into the IPv6/XFRM pipeline, letting route optimization rewrite IPv6 source/destination addresses while carrying original addresses in mobility-specific extension headers.

Risks: correctness is tightly bound to header length calculations (`calc_padlen`, `x->props.header_len`) and in-place skb/header rewrites; reject/report path includes its own rate limiter keyed by timestamp/iif/src/dst; MH filtering rejects malformed traffic by generating ICMP parameter problems, so bugs here affect interop and security posture.

Study notes: read the two XFRM type objects first, then compare `*_input` vs `*_output` behavior to see the address-swapping model. `mip6_destopt_reject` is the most policy-heavy path.
