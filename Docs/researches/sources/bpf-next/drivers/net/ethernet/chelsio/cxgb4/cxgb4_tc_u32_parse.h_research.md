# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32_parse.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32_parse.h`
- Purpose: declarative translation tables and helpers that map u32 offsets/masks into `struct ch_filter_specification` fields, including support for next-header “jumps.”
- Important symbols: `struct cxgb4_match_field`; IPv4/IPv6 fill helpers for TOS, frag, proto, src/dst addresses; `cxgb4_fill_l4_ports()`; static descriptor arrays `cxgb4_ipv4_fields`, `cxgb4_ipv6_fields`, `cxgb4_tcp_fields`, `cxgb4_udp_fields`; `struct cxgb4_next_header` plus `cxgb4_ipv4_jumps[]` and `cxgb4_ipv6_jumps[]`; `struct cxgb4_link` and flexible array `struct cxgb4_tc_u32_table`.
- Dependencies: tc u32 selector/key structs, endianness helpers, `struct ch_filter_specification`.
- Integration role: pure translation layer used by `cxgb4_tc_u32.c` to recognize legal u32 programs and cache link/jump state.
- Risks: offsets are hardcoded to exact wire header layouts; IPv4 frag handling only accepts specific encodings; IPv6 support assumes jumps directly past the fixed 40-byte header and does not model extension headers.
- Study notes: this file effectively documents the supported u32 subset better than the code in `cxgb4_tc_u32.c`.
