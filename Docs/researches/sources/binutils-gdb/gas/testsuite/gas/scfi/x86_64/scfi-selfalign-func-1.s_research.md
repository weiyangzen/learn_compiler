# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-selfalign-func-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-selfalign-func-1.s`
Purpose: SCFI testcase for self-aligning functions that mask `%rsp` to 16-byte alignment. Symbols/config: `self_aligning_foo`; after normal frame setup, `andq $-16,%rsp`, local allocation, `leave`, and manually noted CFI expectations. Dependencies/integration: SCFI should accept untraceable `%rsp` after alignment when `%rbp` anchors CFA. Risks/study: realistic compiler pattern.
