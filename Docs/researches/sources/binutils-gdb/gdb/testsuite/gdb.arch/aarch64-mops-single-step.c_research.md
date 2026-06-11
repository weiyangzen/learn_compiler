# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-mops-single-step.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-mops-single-step.c`
Purpose: exercises single-stepping across AArch64 MOPS memset/memcpy/memmove instruction triplets. Important symbols: `TEST_STRING`, `BUF_SIZE`, locals `source/dest/p/q/size/zero`, and asm sequences `setp/setm/sete`, `cpyfp/cpyfm/cpyfe`, `cpyp/cpym/cpye` followed by `prfm`; dependency is AArch64 MOPS support. Integration/risk/study: the `prfm` markers are deliberate sentinels for post-sequence PC checks; risk is high architectural specificity and dependence on assembler/kernel support for these newer instructions.
