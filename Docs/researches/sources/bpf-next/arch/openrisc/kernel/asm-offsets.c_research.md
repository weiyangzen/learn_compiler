# Research: sources/bpf-next/arch/openrisc/kernel/asm-offsets.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/asm-offsets.c`
- Purpose: emits C-derived offsets/constants for assembly.
- Important symbols: `TI_*`, `TASK_*`, `PT_SIZE`, `INT_FRAME_SIZE`, `NUM_USER_SEGMENTS`.
- Dependencies/integration: feeds `asm-offsets.h` consumed heavily by `entry.S` and `head.S`.
- Risks/study notes: any `thread_info`/`pt_regs` change must be mirrored by regenerating and reviewing these offsets.
