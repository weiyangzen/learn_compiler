# Research: sources/binutils-gdb/gdb/features/loongarch/lasx.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/lasx.xml`
Declarative description of LASX 256-bit vector registers and their multiple typed views. The important configuration is the `lasxv` union, which lets GDB inspect the same raw register as packed floats, ints, or two 128-bit unsigned chunks. Integration role is optional ISA-extension state layered onto LoongArch targets; study note is that all 32 registers are same-sized and same-typed, making reg numbering/order the main compatibility constraint.
