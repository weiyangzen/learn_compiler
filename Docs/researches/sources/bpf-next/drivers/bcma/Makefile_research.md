# Research: sources/bpf-next/drivers/bcma/Makefile

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/Makefile`
- Purpose: object composition for the BCMA subsystem.
- Important symbols/config: always-built core objects (`main.o`, `scan.o`, `core.o`, `sprom.o`, chipcommon drivers) plus conditional per-feature objects.
- Dependencies: the BCMA Kconfig symbols.
- Integration role: assembles `bcma.o` from bus core, host backends, and optional device/core support.
- Risks/study notes: `CONFIG_BCMA_DEBUG` maps to `-DDEBUG`, so debug logging is compile-time enabled across the subsystem.
