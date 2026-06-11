# Research: sources/binutils-gdb/gas/write.h

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/write.h`
Purpose: public declarations and core data structures for the write/emission subsystem. Important symbols/configuration: fake-label constants `FAKE_LABEL_NAME`/`FAKE_LABEL_CHAR`; struct `fix` (`fixS`) with packed bitfields for relocation metadata, symbol pointers, offsets, dot-state, and backend extension slots; `struct reloc_list`; exported APIs such as `fix_new`, `fix_new_exp`, `write_object_file`, `relax_segment`, `number_to_chars_*`, and `as_bad_subtract`. Dependencies/integration: included by assembler core/backend code that needs to create fixups or participate in relaxation/output; layout must stay consistent with backend macros like `TC_FIX_TYPE` and `USING_CGEN`. Risks/study: `fixS` is central ABI-like internal state, so bitfield size changes are risky; read this header alongside `write.c` to understand what data backends are expected to populate and how fake/local labels are recognized.
