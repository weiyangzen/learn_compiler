# Research: sources/binutils-gdb/gdb/features/mips64-dsp-linux.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips64-dsp-linux.c`
Generated Linux MIPS64 description with CPU, CP0, double-precision FPU, 64-bit DSP accumulators, and Linux `restart`. Important quirks are 64-bit FP registers using `ieee_double`, 64-bit `restart`, but 32-bit `dspctl`. That mixed-width DSP control register is the main thing to remember when validating consumers or serializers.
