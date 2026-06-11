# Research: sources/binutils-gdb/gold/testsuite/text_section_grouping.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/text_section_grouping.cc`
- Purpose: emits `.text.hot.*`, `.text.startup.*`, and `.text.unlikely.*` functions to test section grouping/reordering.
- Symbols/config: `hot_*`, `startup_*`, `unlikely_*`, trivial `main`. Integration: linker should group by prefix unless `--no-text-reorder` is used. Risk/study: symbol order in dumps is the observable outcome.
