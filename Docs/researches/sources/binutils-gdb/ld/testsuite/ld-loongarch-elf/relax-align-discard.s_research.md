# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align-discard.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align-discard.s`
Purpose: Verifies `R_LARCH_ALIGN` handling when section-name symbols interact with discard logic. Important symbols/config: two executable sections, `.cfi_*` directives, `break` instructions around `.p2align 5`. Integration/risk/study: combines relaxation with unwind metadata; section-name-symbol choice is the regression target.
