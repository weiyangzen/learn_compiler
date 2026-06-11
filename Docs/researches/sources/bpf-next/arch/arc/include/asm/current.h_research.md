# Research: sources/bpf-next/arch/arc/include/asm/current.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/current.h`
Provides `current` as global register `gp` when `CONFIG_ARC_CURR_IN_REG` is enabled, otherwise falls back to asm-generic `current`. Integration role is performance-sensitive current-task access across C and assembly. Risk: compiler flags and every compilation unit must agree on the reserved `gp` convention.
