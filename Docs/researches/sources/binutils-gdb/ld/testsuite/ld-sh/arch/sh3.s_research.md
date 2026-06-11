# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh3.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh3.s`
- Purpose: generated corpus for full `sh3`, primarily adding MMU-related instruction acceptance on top of `sh3-nommu`.
- Important symbols/configuration: label `sh3:`; the only introduced opcode is guarded by `arch_sh3_up`.
- Visible instruction coverage: the sole new instruction is `ldtlb`, while all other content is inherited from `sh3-nommu` and earlier SH2/SH baselines.
- Dependencies/integration role: this file is essentially a superset boundary check. It ensures the toolchain distinguishes MMU-capable SH3 from `sh3-nommu`.
- Risks/study notes: because the delta is one instruction, breakage here usually means an architecture-classification or inheritance bug, not a broad parser problem. This file is best read as a diff against `sh3-nommu.s`.
