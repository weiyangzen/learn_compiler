# Research: sources/bpf-next/net/6lowpan/nhc.h

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc.h`
- Purpose: shared ABI for NHC modules plus macros to define/register them.
- Important symbols: `struct lowpan_nhc`, `LOWPAN_NHC(...)`, `module_lowpan_nhc(...)`, exported function prototypes for add/del/compress/uncompress.
- Dependencies: core kernel module APIs, `sk_buff`, IPv6, and 6LoWPAN headers.
- Integration role: each concrete NHC module instantiates a `static const struct lowpan_nhc` and uses `module_lowpan_nhc()` to hook module init/exit into the central registry.
- Risks: header declares `struct lowpan_nhc *lowpan_nhc_by_nexthdr(u8 nexthdr);` but this file set exposes no implementation here; consumers must rely only on actually linked definitions elsewhere.
- Study notes: `nexthdrlen` is part of the interface and drives `skb_pull()` / reserved-space logic in `nhc.c`, so even “ID-only” modules still need a coherent length.
