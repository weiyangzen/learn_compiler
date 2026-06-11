# Research: sources/binutils-gdb/gdb/features/loongarch/base64.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/base64.xml`
Declares the 64-bit LoongArch core register set with explicit pointer typing for `r1`, `r2`, `r3`, `r22`, `pc`, and `badv`. Its role is ABI-visible register layout for GDB remote descriptions and native target descriptions. Study note: `orig_a0` being 64-bit here indicates syscall restart/debug support on LP64 targets, while extension registers are intentionally split into separate features.
