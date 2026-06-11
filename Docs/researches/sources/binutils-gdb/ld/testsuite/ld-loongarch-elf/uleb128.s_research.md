# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/uleb128.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/uleb128.s`
Purpose: Imported-style test for linker processing of `add_uleb128/sub_uleb128` relocation pairs. Important symbols/config: two `.uleb128 Lx - Ly` encodings separated by alignment and large spaces. Integration/risk/study: linker relaxation must recompute variable-length ULEB outputs correctly when label distances change.
