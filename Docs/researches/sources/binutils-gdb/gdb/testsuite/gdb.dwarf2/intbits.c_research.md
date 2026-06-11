# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/intbits.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/intbits.c`
Data-oriented fixture for integer/bitfield DWARF decoding, exporting several byte buffers (`i16_m1`, `u16_1`, `u32_m2`, `u32_1`, `u32_1_off`, `be30_1_off`, `u32_0`, `just_bit_0`) with carefully chosen bit patterns. The comments are the spec: they define signedness, width, offset, and endianness expectations. Integration role is to let synthetic DWARF read primitive values from memory bitfields; risk is that correctness depends on external DWARF explicitly setting endianness as the comments assume.
