# Research: sources/bpf-next/include/net/erspan.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/erspan.h`
Purpose: ERSPAN header definitions and inline builders for mirrored GRE traffic. Important symbols: ERSPAN version/mask constants, `enum erspan_encap_type`, `struct erspan_base_hdr`, field getter/setters, header-length helper, `erspan_build_header()` / `_v2()`, timestamp generation, and BSO detection. Dependencies/integration: used by GRE/ERSPAN encapsulation code, consumes skb/IP header state and UAPI ERSPAN metadata structs. Risks/study notes: the base header uses endian-dependent bitfields; builders assume sufficient skb headroom and parse VLAN tags in-place; ERSPAN v2 timestamp is 32-bit and wraps; the comments distinguish “type II” and “type III” while internal version numbers are `1` and `2`.
