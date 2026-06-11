# Research: sources/bpf-next/include/linux/mtd/ftl.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/ftl.h`
- Purpose: on-media layout definitions for the Flash Translation Layer format.
- Key symbols: packed-ish logical metadata struct `erase_unit_header_t`, flag bits (`HIDDEN_AREA`, `REVERSE_POLARITY`, `DOUBLE_BAI`), and block allocation macros like `BLOCK_FREE()`, `BLOCK_ADDRESS()`, `BLOCK_TYPE()`.
- Dependencies/integration: mostly self-contained format definitions; consumers parse raw flash metadata with these fixed field sizes/macros. Risk/study notes: binary layout is ABI-like, so field widths/order are critical; no explicit `__packed` here means consumers implicitly rely on matching compiler/kernel ABI assumptions.
