# Research: sources/binutils-gdb/gold/testsuite/ver_test_pr33577.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_pr33577.sh`
- Purpose: checks unversioned symbols `foo` and `bar` remain present in both outputs for a recent regression.
- Deps/role: simple grep over two symbol dumps. Risk/study: comments mention linker-generated symbols, but the actual oracle is about user symbols.
