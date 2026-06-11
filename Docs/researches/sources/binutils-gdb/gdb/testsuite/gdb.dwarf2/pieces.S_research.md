# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/pieces.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/pieces.S`
Large handcrafted/frozen i386 DWARF testcase for structure/array/bitfield piecewise variable locations after scalar replacement. Important runtime symbols are `bar`, `f1`-`f6`, and `main`; important debug symbols are loclists `LLST0`-`LLST14`, multiple structure DIEs (`A`, `B`, `C`), and extensive use of `DW_OP_piece` and `DW_OP_bit_piece`. It integrates as a regression for recovering composite values spread across registers, frame slots, constants, and bitfields; main risk is sheer fragility of offsets, piece sizes, and PC ranges.
