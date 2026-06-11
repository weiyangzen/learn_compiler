# Research: sources/bpf-next/drivers/net/fddi/skfp/h/types.h

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/types.h`
Purpose: minimal portability/type/access shim for this driver subset.

- Important symbols: `_packed`, `far`, `_far` compatibility macros; register I/O wrappers `inp`, `inpw`, `inpd`, `outp`, `outpw`, `outpd`.
- Dependencies: `linux/types.h` and implicit `ioread*`/`iowrite*` availability from included kernel I/O headers elsewhere.
- Integration role: nearly every C file includes this first; it standardizes the old driver’s DOS/NDIS-style vocabulary onto Linux kernel primitives.
- Risks: `_packed` is defined empty here, so any actual packing requirement must be handled elsewhere. The `far` compatibility macros are purely syntactic and can hide legacy assumptions.
- Study notes: treat this as a compatibility veneer rather than a standalone type model; the real semantics come from Linux MMIO helpers and the downstream structs.
