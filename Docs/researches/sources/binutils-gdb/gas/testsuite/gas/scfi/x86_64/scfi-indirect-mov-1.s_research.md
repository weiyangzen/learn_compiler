# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-1.s`
Purpose: positive SCFI testcase for manual save/restore via stack slots and indirect `movq`. Symbols/config: `foo`; allocates 56 bytes, uses `.cfi_rel_offset` for `%rbx/%rbp/%r12..%r15`, later restores via loads from `%rsp` offsets. Dependencies/integration: SCFI must recognize indirect memory moves as callee-save spills/restores. Risks/study: strong hand-written assembly reference.
