# Research: sources/binutils-gdb/sim/m32c/syscalls.h

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/syscalls.h`
Header exposing `set_callbacks` and `m32c_syscall`. It is the bridge between memory-mapped syscall trigger logic and host callback installation in GDB mode. No visible complexity beyond defining that coupling.
