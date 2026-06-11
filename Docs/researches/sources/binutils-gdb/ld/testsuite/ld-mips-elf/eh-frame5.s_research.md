# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/eh-frame5.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/eh-frame5.s`
Purpose: Tests EH personality pointer relocation choices for local/hidden/global/external and indirect forms. Important symbols/config: functions `f1`..`f8`, `.cfi_personality` encodings `0x0` and `0x80`, LSDA symbol, data pointers `*_indirect_ptr`. Integration/risk/study: key distinction is whether linker emits direct relocations, GOT, or indirect references based on symbol binding/visibility.
