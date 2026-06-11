# Research: sources/bpf-next/arch/powerpc/include/asm/task_size_64.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/task_size_64.h`
Purpose: defines supported 64-bit task address limits (64TB..4PB), 32-bit compat task size, default map windows, stack tops, and mmap boundary helpers. Dependencies/integration: behavior pivots on `CONFIG_PPC_64K_PAGES` and `CONFIG_PPC_BOOK3S_64`, plus runtime `is_32bit_task()`; risk/study note: `arch_get_mmap_base()`/`arch_get_mmap_end()` encode mixed 32/64-bit placement policy, so any ABI change here affects user VA layout and MAP_FIXED validation.
