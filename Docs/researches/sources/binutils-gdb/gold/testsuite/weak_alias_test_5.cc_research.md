# Research: sources/binutils-gdb/gold/testsuite/weak_alias_test_5.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_alias_test_5.cc`
- Purpose: tests versioned weak aliasing.
- Symbols/config: `versioned_symbol@@VER1`, weak alias `versioned_alias@@VER2`, `t2()` validates both read as `1`. Integration: extends weak-alias tests into symbol versioning space. Risk/study: alias and target intentionally have different default versions.
