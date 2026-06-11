# Research: sources/binutils-gdb/sim/ppc/psim.h

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/psim.h`
Public simulator API for frontends: lifecycle, command parsing, run control, halt status, device/event/CPU access, and register/memory manipulation. Study note: this header defines the special `which_cpu` conventions (`-1` for all CPUs in some paths, `MAX_NR_PROCESSORS` for “current” CPU) that the implementation relies on.
