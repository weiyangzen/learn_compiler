# Research: sources/binutils-gdb/ld/testsuite/ld-m68k/tls-gd-3.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-gd-3.s`
Purpose: GD relocation against hidden locally defined TLS symbol. Important symbols/config: `foo`, hidden `x` in `.tdata`, `pea x@TLSGD(%a5)`. Integration/risk/study: checks whether local visibility affects GD handling.
