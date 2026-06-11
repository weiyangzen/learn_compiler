# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4a.s

Source group: `group-000266-33c6b0a9396e`
Grouped report: `Docs/researches/groups/group-000266-33c6b0a9396e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4a.s`
- Purpose: generated positive test for full `sh4a`, adding the final FP architecture toggle `fpchg` on top of `sh4a-nofpu` and full SH4 floating-point support.
- Important symbols/configuration: `.section .text`, label `sh4a:`, only locally introduced instruction is `fpchg`; everything else is inherited, including SH4 vector/matrix FP ops and SH4A no-FPU sync/cache ops.
- Dependencies: generator-driven from the opcode table; depends on the full architecture ancestry captured in comments, especially `sh4`, `sh4a-nofpu`, and FP-capable ancestors.
- Integration role: serves as the maximal visible SH-family acceptance matrix in this subset, combining integer, privileged, cache, synchronization, scalar FP, double FP, and vector/matrix FP instructions.
- Risks and study notes: because `fpchg` is the only explicit delta, many failures will actually originate in inherited architecture tagging. Study `fpchg` together with `frchg` and `fschg`: the three together mark SH4/SH4A FP mode and register-view transitions more than new arithmetic capability.
