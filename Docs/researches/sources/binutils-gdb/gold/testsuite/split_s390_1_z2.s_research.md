# Research: sources/binutils-gdb/gold/testsuite/split_s390_1_z2.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390_1_z2.s`
- Purpose: zarch conditional call, no add-immediate.
- Symbols/config: `ear`, compare against thread control, descriptor `.L1` with `0x100`. Role: validates conditional branch rewrite form (`jgl` vs `jg`). Risk/study: exact register/thread-block offsets are ABI-specific.
