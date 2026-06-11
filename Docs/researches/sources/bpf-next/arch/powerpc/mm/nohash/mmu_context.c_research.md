# Research: sources/bpf-next/arch/powerpc/mm/nohash/mmu_context.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/mmu_context.c`
Manages ASID/PID-style MMU contexts for nohash PPC MMUs. Key data structures are `context_map`, per-CPU `stale_map`, `context_mm`, and counters `next_context`/`nr_free_contexts`; `switch_mmu_context()` allocates or steals contexts, handles SMP stale tracking, writes hardware context via `set_context()`, and updates KUAP-visible thread PID state on BookE. `steal_context_smp()`, `steal_context_up()`, and `steal_all_contexts()` encode the replacement strategies for limited context spaces.

Dependencies span memblock boot allocation, CPU hotplug, TLB flush helpers, CPU thread sibling iteration, and architecture registers like `SPRN_PID` or 8xx-specific `M_TWB`/`M_CASID`. Integration role is central: every nohash task switch passes through this code. Risks are scalability from the global raw spinlock, non-LRU stealing under heavy PID pressure, and the assumption that offline/onlined CPUs have clean TLB state.
