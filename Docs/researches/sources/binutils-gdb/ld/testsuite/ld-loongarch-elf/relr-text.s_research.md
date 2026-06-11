# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-text.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-text.s`
Purpose: DT_RELR test involving text relocations and alignment. Important symbols/config: hidden global `foo` in `.text`, `.quad foo` in code after `.p2align 5`. Integration/risk/study: combines `DT_TEXTREL` with `R_LARCH_ALIGN`, so relocation packing must not break executable-section semantics.
