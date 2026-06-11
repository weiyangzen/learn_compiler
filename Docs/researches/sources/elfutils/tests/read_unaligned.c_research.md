# Research: sources/elfutils/tests/read_unaligned.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/read_unaligned.c`
Purpose: exhaustive unit test for internal unaligned integer readers across signed/unsigned widths and both byte orders. Important symbols: value tables (`u8_nums`..`s64_nums`) and golden byte arrays (`le_mem`, `be_mem`) define expectations; `Dwarf dbg_le/dbg_be` toggle `other_byte_order`; `read_{2,3,4,8}{u,s}byte_unaligned_inc` are asserted against every case. Dependencies: internal `libdwP.h` and `memory-access.h`, host endianness macros from `<endian.h>`. Integration role: protects low-level memory decoding primitives used throughout DWARF parsing. Risks/study notes: uses packed bitfield union for 24-bit generation, which is compiler-sensitive; write mode regenerates the golden arrays for maintenance.
