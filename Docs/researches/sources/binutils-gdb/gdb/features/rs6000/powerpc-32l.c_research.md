# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-32l.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-32l.c`
Generated 32-bit PowerPC Linux description. It adds the Linux feature after core and FPU, putting `orig_r3` and `trap` at `71` and `72`. The integration role is generic PowerPC plus Linux syscall/debug state; risk is using it where a bare-metal or non-Linux stub expects only 71 registers.
