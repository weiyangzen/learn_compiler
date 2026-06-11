# Research: sources/binutils-gdb/gdb/features/mips-linux.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips-linux.c`
Generated Linux MIPS description with CPU, CP0, FPU, and Linux `restart`. It sets architecture `mips` and Linux OSABI, then builds features with fixed numbers ending in `restart` at `72`. Compared with the DSP variant, the absence of DSP means later register numbering differs, which is the main compatibility risk.
