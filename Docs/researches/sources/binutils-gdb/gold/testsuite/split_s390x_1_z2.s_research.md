# Research: sources/binutils-gdb/gold/testsuite/split_s390x_1_z2.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_z2.s`
- Purpose: s390x conditional split-stack call without added stack delta.
- Symbols/config: builds 64-bit TCB pointer from `ear/sllg/ear`, compares with stack, descriptor `0x100`. Role: branch-form conversion test. Risk/study: sensitive to low-level ABI thread-pointer access.
