# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4.s`
- Purpose: generated exhaustive corpus for full `sh4`, combining SH4 control/cache state with the widest floating-point and vector-style instruction set in this group.
- Important symbols/configuration: label `sh4:`; introduced opcodes are guarded by `arch_sh4_up`, while many inherited FP double-register forms come from `arch_sh2a_or_sh4_up`. The file still uses `.align 2` before PC-relative long forms.
- Visible instruction coverage: newly introduced SH4-only FP/vector instructions are `fipr`, `frchg`, `fsca`, `fsrra`, and `ftrv`. Inherited content already includes SH2E scalar FP, SH2A/SH4 double-register forms (`dr*`, `xd*`, `fschg`, `fcnv*`), and SH4 non-FPU state (`SGR`, `DBR`, cache ops).
- Dependencies/integration role: this is the top-level acceptance corpus for SH4 and the broadest architecture-union test in the set.
- Risks/study notes: this is the most alias-dense file. Register classes (`fr`, `dr`, `xd`, `fv`, `xmtrx`, `FPUL`) and mode-switch instructions (`frchg`, `fschg`) are easy failure points when opcode tables change. Study it in layers: non-FPU SH4 state, inherited scalar/double FPU, then SH4 vector/matrix extensions.
