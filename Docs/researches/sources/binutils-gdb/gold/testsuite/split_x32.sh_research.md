# Research: sources/binutils-gdb/gold/testsuite/split_x32.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_x32.sh`
- Purpose: validates x32 split-stack rewriting, same structure as i386/x86_64 suites.
- Deps/role: regexes for `%fs:0x40` checks, `__morestack(_non_split)`, stack deltas, failures, and mixed-mode rejection. Risk/study: depends on x32 disassembler syntax and register-width conventions.
