# Research: sources/binutils-gdb/gold/testsuite/ver_test_14.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_14.sh`
- Purpose: validates version-script effects on selected C++ symbols and that `t4_2a` stays unversioned/base-hidden as intended.
- Deps/role: regexes allow optional address fields in symbol dump. Risk/study: checks both positive versioning and absence of unintended `Base` entries.
