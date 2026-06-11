# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-weak-local.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-weak-local.s`
Purpose: Local-definition counterpart for a weak data symbol. Important symbols/config: `.weak g_nopic`, local `.data` object, `%pc_hi20/%pc_lo12` addressing, debug info with a concrete symbol location. Integration/risk/study: checks that weakness does not force GOT indirection when the definition is local and non-preemptible.
