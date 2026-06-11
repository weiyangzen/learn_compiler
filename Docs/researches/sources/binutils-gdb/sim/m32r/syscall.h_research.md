# Research: sources/binutils-gdb/sim/m32r/syscall.h

Source group: `group-000626-38bda9a2505c`
Grouped report: `Docs/researches/groups/group-000626-38bda9a2505c_research.md`

## `sources/binutils-gdb/sim/m32r/syscall.h`
Constant table mapping Linux target syscall names to numeric IDs expected by the M32R simulator trap layer. It covers classic Linux syscall numbering, including legacy aliases (`pread`/`pread64`, `madvise1`) and newer ranges up through `vserver`. The file has no logic; its integration role is to let `traps.c` decode `TRAP_LINUX_SYSCALL` register values into host syscall emulation branches. Main risk is drift: wrong numbers or stale ABI assumptions break user-environment syscall emulation silently. Study it alongside `m32r_trap` because this header defines the target-side ABI contract.
