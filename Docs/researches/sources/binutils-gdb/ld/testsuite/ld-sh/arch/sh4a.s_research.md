# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4a.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4a.s`
Generated assembler acceptance file for full `sh4a`, extending the no-FPU baseline with FPU state-change support. Important symbols are label `sh4a`, new instruction `fpchg`, and the long inherited set including SH4A-noFPU ops plus SH floating-point instructions and register transfers (`FPUL`, `FPSCR`, `frchg`, `fsca`, `ftrv`). It integrates with gas/ld SH arch tests by validating the architecture mask decisions embedded in comments. Main risk is stale generation against `sh-opc.h`; study this as a concrete map of which opcodes become available once SH4A FPU support is enabled.
