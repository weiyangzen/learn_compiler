# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/start_stop.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/start_stop.s`
Purpose: Tests synthesized `__start_SEC`/`__stop_SEC` symbols. Important symbols/config: section `sec1`, `_start`, GOT references to `__start_sec1` and `__stop_sec1`, both marked hidden. Integration/risk/study: linker must materialize those boundary symbols for a custom named section.
