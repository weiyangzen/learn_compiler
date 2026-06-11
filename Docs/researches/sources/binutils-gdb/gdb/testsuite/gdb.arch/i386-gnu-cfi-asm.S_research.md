# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-gnu-cfi-asm.S

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-gnu-cfi-asm.S`
Purpose: handcrafted DWARF CFI/unwind test for GNU extension `DW_CFA_GNU_negative_offset_extended`. Main code symbol is `gate`, but most of the file is explicit `.debug_frame`, `.eh_frame`, `.debug_loc`, `.debug_info`, and abbrev/string sections. Integration role is to feed GDB custom unwind metadata rather than compiler-emitted defaults; the marked `CHANGE` bytes are the core of the testcase. Risk/study note: this is binary-tooling-sensitive assembly, so even small edits to offsets/labels break the intended unwind encoding.
