# Research: sources/binutils-gdb/gdb/features/riscv/64bit-cpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/64bit-cpu.xml`
Declarative RV64 CPU register schema with hard-coded legacy numbering and 64-bit widths. It provides debugger-visible ABI naming for the canonical integer register file. Study note: the same ABI-name choice (`fp` instead of `s0`) appears here, reinforcing that these descriptions optimize for user-facing debugger semantics.
