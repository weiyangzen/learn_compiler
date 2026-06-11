# Research: sources/binutils-gdb/gold/testsuite/split_s390x_1_n1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_n1.s`
- Purpose: no-frame, address-load test for s390x.
- Symbols/config: `larl %r2, fn2`, split-stack note. Role: output should remain a simple address materialization. Risk/study: ensures linker does not over-transform non-call patterns.
