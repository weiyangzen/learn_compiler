# Research: sources/bpf-next/arch/nios2/mm/mmu_context.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/mm/mmu_context.c`
Purpose: ASID/versioned MMU-context allocator and switcher. Important symbols are `PID_*`, `VERSION_*`, `FIRST_CTX`, `next_mmu_context`, `mmu_context_init()`, `get_new_context()`, `switch_mm()`, `activate_mm()`, and `get_pid_from_context()`; it depends on runtime `cpuinfo` TLB PID bits and TLB/cache flush routines. Integration role: scheduler/MMU bridge; risk: ASID wrap triggers global cache+TLB flush, so PID-bit sizing directly affects performance.
