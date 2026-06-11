# Research: sources/bpf-next/arch/powerpc/include/asm/task_size_32.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/task_size_32.h`
Purpose: computes 32-bit user/kernel virtual layout constants (`USER_TOP`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`, module window placement) from config knobs. Dependencies/integration: depends on `CONFIG_PPC_8xx`, `CONFIG_PPC_BOOK3S_32`, `CONFIG_TASK_SIZE`, `CONFIG_PAGE_OFFSET`, `CONFIG_MODULES_SIZE`, and Linux size macros; risk/study note: the `#error` guards user/kernel overlap, and small alignment differences here directly affect mmap search space and module addressability.
