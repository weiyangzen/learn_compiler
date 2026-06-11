# Research: sources/binutils-gdb/gdb/features/riscv/32bit-cpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/32bit-cpu.xml`
Declarative RV32 CPU feature with ABI register names and 32-bit widths. The file explicitly documents hard-coded numbering for backward compatibility, which is the key configuration constraint. Study note: `fp` is used as the architectural alias in place of `s0`, matching debugger/user ABI expectations rather than raw ISA naming.
