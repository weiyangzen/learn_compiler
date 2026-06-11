# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/x86-64/compressed-1.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/x86-64/compressed-1.s`
Purpose: 64-bit counterpart to `i386/compressed-1.s`, combining tiny code with classic DWARF sections. Key symbols/config: functions `foo1`/`foo2`, 64-bit address-size fields in `.debug_info` and `.debug_aranges`, `.debug_pubnames`, `.debug_str`, and `.cfi_sections .debug_frame`; `foo1` jumps to external `bar`. Integration: likely used in debug-section compression and symbolized disassembly tests on x86-64. Risks/study: same metadata brittleness as the i386 variant, but with 64-bit address forms.
