# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_fp16-inval-bcast.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_fp16-inval-bcast.s`
Purpose: negative test for illegal FP16 broadcast factors. Important config/symbols: invalid `{1to16}`, `{1to32}`, `{1to64}`, `{1to8}`, `{1to4}` forms applied to conversions, compares, fused arithmetic, and complex FP16 ops in both syntaxes. Dependencies/integration: semantic validation of broadcast width, not general opcode parsing. Risks/study notes: this is a pure “reject the wrong broadcast” file; similar mnemonics are valid elsewhere with different counts.
