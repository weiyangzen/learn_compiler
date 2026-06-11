# Research: sources/bpf-next/drivers/extcon/Makefile

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/Makefile`
- Purpose: object list for the extcon core and all enabled extcon providers.
- Important symbols/config: `extcon-core.o` is composed from `extcon.o` and `devres.o`; each driver object is gated by its Kconfig symbol.
- Integration/study notes: this is the glue showing `devres.c` as part of the core rather than a separate module and confirming which files in this subset compile directly into extcon support.
