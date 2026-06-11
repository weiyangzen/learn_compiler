# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/undefweak_le.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/undefweak_le.s`
Purpose: TLS LE access to hidden undefined weak symbol. Important symbols/config: `%le_hi20_r/%le_add_r/%le_lo12_r` against `undefweak_le`, followed by `.weak` and `.hidden`. Integration/risk/study: undefined weak TLS references are edge cases for relocation resolution and zero/null semantics.
