# Research: sources/binutils-gdb/gdb/features/riscv/32bit-fpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/32bit-fpu.xml`
RV32 floating-point feature using 32-bit `ieee_single` registers and 32-bit `fcsr`. It exists as an optional extension on top of the RV32 CPU feature. Study note: explicit `regnum="33"` on `ft0` and `68` on `fcsr` anchor legacy numbering while intermediates are implied by order.
