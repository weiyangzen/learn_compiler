# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-wig.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-wig.s`
Massive instruction corpus for WIG and related AVX/VEX encodings, spanning BMI/LWP/KMASK forms and a very large SSE/AVX vector instruction set with occasional `{store}` decorators. Its integration role is broad binary-tooling coverage: parser, prefix choice, alias handling, operand typing, and VEXization across many mnemonic families. The main risk is sheer surface area: a single backend change can break many unrelated cases, so this file is best studied as a coverage inventory rather than a coherent algorithm.
