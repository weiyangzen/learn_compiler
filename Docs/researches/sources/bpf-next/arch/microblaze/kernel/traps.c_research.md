# Research: sources/bpf-next/arch/microblaze/kernel/traps.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/traps.c`
Trap bootstrap and human-readable stack dumping. `trap_init()` enables hardware exceptions, `show_stack()` hex-dumps remaining thread stack and invokes `microblaze_unwind()`, and the `kstack=` boot parameter limits dump depth; integration is with unwind and lock-debug reporting. Risk is mainly diagnostic fidelity when frame recovery heuristics fail.
