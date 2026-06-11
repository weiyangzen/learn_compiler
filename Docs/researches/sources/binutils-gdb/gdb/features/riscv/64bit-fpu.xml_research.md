# Research: sources/binutils-gdb/gdb/features/riscv/64bit-fpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/riscv/64bit-fpu.xml`
Declarative RV64 FPU feature with `riscv_double` union and 32 FP registers plus `fcsr`. It is the schema source for the generated C builder and supports both single- and double-precision interpretation of 64-bit FP storage. Study note: `fcsr` stays 32-bit even on RV64, which is easy to mishandle when building generic register-size tables.
