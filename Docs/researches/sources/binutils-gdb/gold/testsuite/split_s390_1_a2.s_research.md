# Research: sources/binutils-gdb/gold/testsuite/split_s390_1_a2.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390_1_a2.s`
- Purpose: permitted-adjustment counterpart to `a1`, adding `.note.GNU-no-split-stack`.
- Symbols/config: same body plus no-split note. Role: checks that failure can be suppressed/accepted. Risk/study: note semantics are the actual contract.
