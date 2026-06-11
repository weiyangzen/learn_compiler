# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-16bit.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-16bit.s`
Wrapper that sets `.code16`, includes unseen `avx.s`, then adds one explicit `vaddps (%bx),%ymm6,%ymm2` after restoring `.att_syntax prefix`. Visible purpose is AVX parsing/encoding in 16-bit mode; because `avx.s` is not shown, only the wrapper behavior and the extra BX-addressing case can be analyzed here.
