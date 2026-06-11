# Research: sources/binutils-gdb/gdb/features/loongarch/fpu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/fpu.xml`
Schema for LoongArch FPU registers, centered on the `fputype` union and grouped under `float`. It integrates as the floating-point extension to the base core feature and exposes both data registers and FP condition/control state. Study note: there is no explicit vector aliasing here, so any LSX/LASX overlap must be handled by higher-level architecture logic rather than this XML alone.
