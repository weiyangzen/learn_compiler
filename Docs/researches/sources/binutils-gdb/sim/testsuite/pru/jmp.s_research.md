# Research: sources/binutils-gdb/sim/testsuite/pru/jmp.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/jmp.s`
Purpose: verifies PRU call/return and indirect jump behavior. Key symbols are `func1`, `%pmem(1f)` for code-address materialization, and post-call register check `r10 == 11`; it integrates basic control-flow semantics with [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc). Risk is narrow coverage: it proves happy-path linkage and indirect `jmp r0`, not stack corruption or misaligned targets.
