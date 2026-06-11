# Research: sources/binutils-gdb/gdb/features/mips64-fpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips64-fpu.xml`
Defines the 64-bit MIPS FPU as 32 `ieee_double` registers plus 64-bit `fcsr` and `fir`. It integrates into 64-bit MIPS target descriptions. Study note: widening control registers to 64 bits differs from many architectures and must match target-side register save layout exactly.
