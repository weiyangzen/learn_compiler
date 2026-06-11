# Research: sources/binutils-gdb/gold/testsuite/ver_test_pr23409.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_pr23409.sh`
- Purpose: verifies linker-generated symbols `_end`, `_edata`, `__bss_start` get correct default version `@@VER1`.
- Deps/role: positive and negative grep checks. Risk/study: guards linker-synthesized symbol versioning, not user-defined symbols.
