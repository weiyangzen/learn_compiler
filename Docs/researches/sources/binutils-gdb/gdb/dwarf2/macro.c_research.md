# Research: sources/binutils-gdb/gdb/dwarf2/macro.c

Source group: `group-000299-2710c2f58ca8`
Grouped report: `Docs/researches/groups/group-000299-2710c2f58ca8_research.md`

## `sources/binutils-gdb/gdb/dwarf2/macro.c`
- Purpose: parses DWARF macro sections (`.debug_macinfo`, `.debug_macro`, GNU variants, DWZ/supplementary forms) and populates GDB’s macro tables for a compilation unit.
- Important symbols/configuration: `macro_start_file`, `parse_macro_definition`, `skip_form_bytes`, `skip_unknown_opcode`, `dwarf_parse_macro_header`, `dwarf_decode_macro_bytes`, `dwarf_decode_macros`. Handles direct strings, `strp`, `strx`, supplementary strings, imports, vendor opcodes, and the two-pass “find main file first, then decode” workflow.
- Dependencies: depends on DWARF section readers, LEB/string readers, line table file-name resolution, `buildsym_compunit`, `macrotab`, DWZ string access, and complaint/reporting utilities.
- Integration role: converts macro debug records into `macro_table` state attached to the compilation unit builder, preserving include nesting and command-line vs source-file definitions.
- Risks: tolerant-but-complex malformed-input handling; recursive `DW_MACRO_import` must be cycle-broken with `include_hash`; correctness depends on line-header file numbering; section flavor differences and form skipping logic are easy places for silent desync after corruption.
- Study notes: the first-pass/second-pass structure matters: first it identifies the base source file so command-line macros can be attached correctly, then it performs real decoding. Clang/GCC quirks are explicitly encoded in complaints and workarounds.
