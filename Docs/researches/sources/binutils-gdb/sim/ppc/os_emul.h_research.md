# Research: sources/binutils-gdb/sim/ppc/os_emul.h

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/os_emul.h`
Defines the opaque `os_emul` interface used by the simulator core and CPUs to initialize emulation and dispatch system-call or pseudo-instruction traps. It is the narrow seam between psim and the platform emulation modules, so behavior depends heavily on whichever backend populated the function pointers.
