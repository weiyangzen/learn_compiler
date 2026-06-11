# Research: sources/binutils-gdb/gold/testsuite/split_s390x_1_a1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_a1.s`
- Purpose: s390x adjustment-failure fixture analogous to s390 `a1`.
- Symbols/config: 64-bit save/restore (`stmg/lmg`), `aghi`, split-stack note. Role: matcher-failure test on 64-bit ABI. Risk/study: same semantics, different instruction widths/register save layout.
