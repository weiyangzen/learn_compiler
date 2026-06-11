# Research: sources/binutils-gdb/gdb/features/mips64-linux.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips64-linux.c`
Generated Linux MIPS64 target description without DSP. It sets architecture/OSABI and emits CPU, CP0, double FPU, then Linux `restart` at regnum `72`. Integration risk mirrors the 32-bit pair: selecting the wrong non-DSP vs DSP description shifts later register numbers.
