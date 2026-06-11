# Research: sources/binutils-gdb/gold/testsuite/ver_test_13.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_13.c`
- Purpose: defines `foo` with explicit non-default version `foo@VER_0` via `.symver`.
- Symbols/config: asm alias, plain `foo()` definition. Integration: paired with script test ensuring version script does not upgrade it to default. Risk/study: tiny but targets subtle precedence between source `.symver` and version script.
