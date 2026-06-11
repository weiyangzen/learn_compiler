# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ada-ffffffff.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ada-ffffffff.S`
Purpose: malformed-DWARF test for an Ada structure type whose `DW_AT_byte_size` is `0xffffffff`. It contains only `.debug_info`/`.debug_abbrev`.
Important symbols/configuration: CU language `DW_LANG_Ada83`, structure type `t`, impossible byte size. Dependencies/integration: GDB should reject or sanitize the bogus size without crashing. Risks/study notes: there is no code section, so this is pure debug-section robustness testing.
