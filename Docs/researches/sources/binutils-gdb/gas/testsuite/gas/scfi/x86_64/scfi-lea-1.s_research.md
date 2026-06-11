# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-lea-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-lea-1.s`
Purpose: positive SCFI testcase for `lea` acting like frame-pointer establishment and dynamic address arithmetic. Symbols/config: `foo`; `lea (%rsp),%rbp` after `push %rbp`, later several non-CFA-affecting `lea`s, then `leaq -8(%rbp),%rsp` for teardown. Dependencies/integration: SCFI must treat some `lea` as CFA register moves and others as ordinary arithmetic. Risks/study: important because optimizers often canonicalize `mov` into `lea`.
