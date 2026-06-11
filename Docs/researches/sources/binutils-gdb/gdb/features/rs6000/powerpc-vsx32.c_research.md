# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32.c`
Generated 32-bit PowerPC VSX target description without Linux-only syscall pseudo-registers. It defines `tdesc_powerpc_vsx32`, sets architecture `powerpc:common`, then emits core, FPU, AltiVec, and VSX registers, including the `vec128` union and `vs0h`-`vs31h` high halves. Dependencies are the target-description helpers and the XML source; its role is the runtime C form consumed by GDB’s target-description registry. Risk centers on register-number continuity across features, especially where core uses sparse numbering (`pc` at 64) while vector features continue from 71.
