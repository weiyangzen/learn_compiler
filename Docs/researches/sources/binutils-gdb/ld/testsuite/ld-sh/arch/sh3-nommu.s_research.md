# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh3-nommu.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh3-nommu.s`
- Purpose: generated corpus for `sh3-nommu`, representing the SH3 control-state expansion without the MMU-only `ldtlb` addition.
- Important symbols/configuration: label `sh3_nommu:` and comments gated by `arch_sh3_nommu_up`; the file is otherwise the standard generated `.text` fixture.
- Visible instruction coverage: the introduced block is small but architectural: `clrs`, `sets`, privileged `SSR`/`SPC` moves, and banked general-register transfers via `r1_bank` plus their predecrement/postincrement memory forms.
- Dependencies/integration role: this file is the base for later `sh3`, `sh3e`, and `sh4` families. Its real value is feature-boundary testing for SH3 privileged-state instructions.
- Risks/study notes: `r1_bank` is a pattern-driven banked-register placeholder, not just a single concrete register. When debugging failures, compare directly with `sh3.s`; the architectural delta is intentionally very small.
