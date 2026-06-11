# Research: sources/binutils-gdb/gdb/arm-bsd-tdep.c

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arm-bsd-tdep.c`
- Purpose: BSD/ARM core-file regset support for `.reg` and `.reg2` sections.
- Important symbols: `ARMBSD_SIZEOF_GREGS`, `ARMBSD_SIZEOF_FPREGS`, `armbsd_supply_gregset`, `armbsd_supply_fpregset`, and `armbsd_iterate_over_regset_sections`.
- Dependencies/integration: depends on `regcache`, `regset`, and ARM register numbering from `arm-tdep.h`. It wires register-note sections into GDB’s generic corefile iteration callback.
- Risks/study notes: supply-only regsets imply this path is for reading cores, not writing them. `armbsd_supply_gregset` also recognizes concatenated FP data following GPRs in `.reg`, so section-size handling matters.
