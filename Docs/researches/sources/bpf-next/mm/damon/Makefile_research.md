# Research: sources/bpf-next/mm/damon/Makefile

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/damon/Makefile`
- Purpose: build map for DAMON core, backends, sysfs support, and optional modules.
- Important configuration: unconditional `core.o`; shared `ops-common.o` for both `DAMON_VADDR` and `DAMON_PADDR`; `modules-common.o` shared by reclaim/lru_sort/stat modules.
- Dependencies: directly mirrors Kconfig symbols and reveals source-level composition boundaries.
- Integration role: shows the subsystem split between generic core, operation backends, user interfaces, and policy modules.
- Study notes: `ops-common.o` being linked into both vaddr and paddr backends signals common folio-aging/filter/migration helpers rather than backend ownership of those primitives.
