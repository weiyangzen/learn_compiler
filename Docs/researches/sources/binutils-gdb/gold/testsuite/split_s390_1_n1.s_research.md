# Research: sources/binutils-gdb/gold/testsuite/split_s390_1_n1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390_1_n1.s`
- Purpose: no-stack-frame case loading a function address with `larl`.
- Symbols/config: `fn1` loads `fn2` into `%r2`, split-stack note. Role: tests non-call code paths are left sensible. Risk/study: expected output just confirms `larl` survives.
