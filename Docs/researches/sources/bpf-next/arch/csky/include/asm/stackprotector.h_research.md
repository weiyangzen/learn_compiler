# Research: sources/bpf-next/arch/csky/include/asm/stackprotector.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/stackprotector.h`
Implements boot-time canary initialization by writing both `current->stack_canary` and global `__stack_chk_guard`. It depends on generic `get_random_canary()` and must be inlined into non-returning early boot code. Risk is early-boot ordering: current task context must already exist.
