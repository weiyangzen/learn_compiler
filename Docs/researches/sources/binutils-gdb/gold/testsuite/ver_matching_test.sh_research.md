# Research: sources/binutils-gdb/gold/testsuite/ver_matching_test.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_matching_test.sh`
- Purpose: validates version-script matching results for `ver_matching_def.cc`.
- Deps/role: checks expected version tags (`V1`, `V2`), absence of `Base` bindings for globals, correct exclusion of locals like `foo1` and linker-added `__bss_start`. Risk/study: very comprehensive oracle for pattern semantics.
