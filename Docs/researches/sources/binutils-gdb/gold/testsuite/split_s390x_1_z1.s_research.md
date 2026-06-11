# Research: sources/binutils-gdb/gold/testsuite/split_s390x_1_z1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_z1.s`
- Purpose: s390x unconditional split-stack descriptor-call case.
- Symbols/config: `.quad` descriptor values, `jg __morestack`, 64-bit frame setup. Role: checks 64-bit descriptor rewriting and continuation offsets. Risk/study: descriptor layout is ABI/toolchain-specific.
