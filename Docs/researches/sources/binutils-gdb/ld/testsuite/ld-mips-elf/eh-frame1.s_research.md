# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/eh-frame1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/eh-frame1.s`
Purpose: Large handcrafted `.eh_frame` generator with multiple CIE/FDE styles and alignment-dependent encodings. Important symbols/config: macros `start_cie`, `start_fde`, `persaug`, `cie_zP`, `cie_zPR`, plus many emitted entries and possible `.discard` FDEs. Integration/risk/study: central testcase for CIE/FDE merging, personality encoding alignment, and discarded-section interaction.
