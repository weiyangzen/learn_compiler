# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/i386/compressed-1.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/i386/compressed-1.s`
Purpose: 32-bit x86 DWARF-compression/source-level debug fixture with two functions. Key symbols/config: functions `foo1`/`foo2`, `.cfi_sections .debug_frame`, classic DWARF v3 `.debug_info/.debug_abbrev/.debug_pubnames/.debug_aranges/.debug_str`; `foo1` jumps to external `bar`. Integration: likely used before/after debug-section compression tests and symbolized disassembly. Risks/study: code is small but debug metadata is tightly coupled to label addresses.
