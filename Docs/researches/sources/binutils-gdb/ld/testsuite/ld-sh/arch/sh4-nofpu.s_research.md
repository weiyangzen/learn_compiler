# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4-nofpu.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4-nofpu.s`
- Purpose: generated corpus for `sh4-nofpu`, i.e. SH4 architectural state without floating-point instructions.
- Important symbols/configuration: label `sh4_nofpu:`; like `sh3e`, its introduced block is empty and the effective instruction set comes from inheritance, especially `sh4-nommu-nofpu` plus SH3 ancestry.
- Visible instruction coverage: inherited SH4-class non-FPU additions visible here include `SGR`/`DBR` transfers, `movca.l`, cache-control ops (`ocbi`, `ocbp`, `ocbwb`), plus older SH3 `ldtlb` and privileged-state instructions.
- Dependencies/integration role: this fixture checks the non-FPU SH4 boundary and is the base comparison point for full `sh4.s`.
- Risks/study notes: since there are no “introduced” lines, failures usually indicate bad ancestor closure. Compare with `sh4-nommu-nofpu.s` for MMU-related inheritance and with `sh4.s` for all FPU/vector deltas.
