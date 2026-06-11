# Research: sources/bpf-next/net/ipv6/rpl_iptunnel.c

Source group: `group-004082-39670a9bd71d`
Grouped report: `Docs/researches/groups/group-004082-39670a9bd71d_research.md`

## `sources/bpf-next/net/ipv6/rpl_iptunnel.c`
- Purpose: lightweight tunnel (LWT) implementation for RPL SRH insertion on ingress/egress.
- Important symbols/config: `struct rpl_lwt` with `dst_cache`, `rpl_build_state`, `rpl_validate_srh`, `rpl_output`, `rpl_input`, and `rpl_do_srh_inline`. Netlink policy accepts only `RPL_IPTUNNEL_SRH`; built state sets both `LWTUNNEL_STATE_INPUT_REDIRECT` and `...OUTPUT_REDIRECT`.
- Dependencies: uses IPv6 routing (`ip6_route_output`, `ip6_route_input`), dst caching, lwtunnel registration, and the compression helpers from `rpl.c` (`ipv6_rpl_srh_compress`). Validation also depends on `ipv6_chk_rpl_srh_loop`.
- Integration role: attaches RPL encapsulation behavior to routes via lwtunnel ops, rewrites skb headers to inject a compressed RPL routing header, then resolves/caches the post-rewrite IPv6 route for forwarding.
- Risks: header rewriting is sensitive to `skb_cow_head`, checksum adjustment, and saved `lwtstate` pointers used to avoid dst reference loops. State validation is intentionally strict: nonzero `cmpri/cmpre`, multicast final segment, inconsistent `hdrlen`, or bad loop check reject the SRH.
- Study notes: output/input paths share the same pattern as other lwt encap modules: try cached dst, rewrite packet, route if needed, cache result unless it would self-reference. `rpl_do_srh_inline` is the core packet transform.
