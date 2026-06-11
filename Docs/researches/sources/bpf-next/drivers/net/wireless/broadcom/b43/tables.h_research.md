# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables.h

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables.h`
- Purpose: public declarations for the static table assets and their expected sizes.
- Important symbols: `B43_TAB_*_SIZE` constants and `extern` declarations for all arrays defined in `tables.c`.
- Dependencies: none beyond basic type visibility from includers.
- Integration role: provides compile-time table size contracts that `tables.c` verifies and consumers can rely on for iteration bounds.
- Risks: the header exposes raw arrays without stronger typing or grouping, so callers must know which table matches which PHY path.
- Study notes: this file is purely declarative; the important part is that size macros are part of the ABI between data tables and their consumers.
