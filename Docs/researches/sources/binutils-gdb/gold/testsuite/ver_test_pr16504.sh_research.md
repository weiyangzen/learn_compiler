# Research: sources/binutils-gdb/gold/testsuite/ver_test_pr16504.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_pr16504.sh`
- Purpose: checks LTO preserves correct versions for undefined/function and IFUNC symbols.
- Deps/role: expects undefined `foo@VER2` and defined resolver-facing `foo@@VER1`. Risk/study: regex allows IFUNC type spelling variation.
