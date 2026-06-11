# Research: sources/bpf-next/arch/parisc/include/asm/mmu_context.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/mmu_context.h`
Manages `space_id` allocation/free, context loading, and `switch_mm` / `activate_mm`, including programming special control registers when `CONFIG_TLB_PTLOCK` is enabled. This sits on the scheduler/MM hot path; SID lifetime and interrupt masking are the main correctness points.
