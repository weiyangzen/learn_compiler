# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-5.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-5.s`
Purpose: Mergeable-section edge case where identical entries collapse but offset-from-`data` references must still preserve page distinctions. Important symbols/config: references to `data + y` for stepped `0x8000` offsets, giant repeated `.word 123456`. Integration/risk/study: technically out-of-section, but valuable for offset bookkeeping under merge folding.
