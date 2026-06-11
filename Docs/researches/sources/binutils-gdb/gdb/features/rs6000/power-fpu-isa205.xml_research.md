# Research: sources/binutils-gdb/gdb/features/rs6000/power-fpu-isa205.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-fpu-isa205.xml`
POWER FPU schema variant with 64-bit `fpscr`, unlike the older/common `power-fpu.xml` 32-bit version. It otherwise exposes the standard 32 double registers. Integration role is ISA-2.05-specific modeling; the main risk is accidentally mixing this with descriptions expecting 32-bit `fpscr`.
