# Research: sources/binutils-gdb/gold/testsuite/section_sorting_name.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/section_sorting_name.cc`
- Purpose: creates many `.text.*`, `.data.*`, and `.bss.*` sections to test `--sort-section=name`.
- Symbols/config: functions in `.text.hot*` and `.text.sorted.*`, variables in `.data.000*` and `.bss.000*`, trivial `main`. Role: symbol addresses after link encode sort order. Risk/study: relies on stable compiler emission of section names and externally visible symbols.
