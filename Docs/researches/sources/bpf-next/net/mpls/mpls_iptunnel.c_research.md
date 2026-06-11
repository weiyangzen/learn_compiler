# Research: sources/bpf-next/net/mpls/mpls_iptunnel.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mpls/mpls_iptunnel.c`
- Purpose: MPLS light-weight tunnel encapsulation module, allowing routes to push MPLS labels using the generic LWT infrastructure.
- Important symbols/config: netlink policy exposes `MPLS_IPTUNNEL_DST` and optional `MPLS_IPTUNNEL_TTL`; `mpls_build_state()` parses labels and derives TTL propagation mode; `mpls_xmit()` performs encapsulation and neighbor transmission.
- TTL logic: tunnel-level TTL `0` means propagate from inner IP header; nonzero means fixed TTL and sets `MPLS_TTL_PROP_DISABLED`; `MPLS_TTL_PROP_DEFAULT` defers to global per-netns MPLS settings.
- Dependencies: uses `lwtunnel_state`, `dst_entry` routing info, IPv4/IPv6 gateway resolution, and shared helpers from `internal.h` for MTU/stats/output validation.
- Integration role: adds `LWTUNNEL_ENCAP_MPLS` ops, fills/compares serialized encap state for netlink, and transmits MPLS over normal routed output devices.
- Risks/study notes: only AF_INET/AF_INET6 route families are handled; gateway-neighbor choice has special 6PE handling for v4-mapped IPv6 gateways; headroom/MTU checks are explicit but encapsulation assumes valid IP headers on input.
