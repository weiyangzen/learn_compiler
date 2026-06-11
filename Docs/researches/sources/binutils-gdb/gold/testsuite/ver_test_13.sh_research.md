# Research: sources/binutils-gdb/gold/testsuite/ver_test_13.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_13.sh`
- Purpose: verifies `foo@VER_0` exists and `foo@@VER_0` does not.
- Deps/role: grep-based symbol-table oracle for PR gold/18703. Risk/study: directly tests default-vs-non-default version handling.
