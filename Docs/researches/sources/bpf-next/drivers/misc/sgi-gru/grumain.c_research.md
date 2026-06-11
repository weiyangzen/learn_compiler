# Research: sources/bpf-next/drivers/misc/sgi-gru/grumain.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grumain.c`
- Purpose: core GRU context manager for ASID allocation, per-thread/per-VMA GRU state allocation, chiplet resource reservation, context load/unload/save/restore, and GRU page-fault handling.
- Important symbols/config: `gru_cpu_fault_map_id()`, ASID flow `gru_wrap_asid()`/`gru_reset_asid_limit()`/`gru_assign_asid()`, resource reservation helpers, `gru_alloc_gts()`, `gru_alloc_thread_state()`, `gru_assign_gru_context()`, `gru_load_context()`, `gru_unload_context()`, `gru_fault()`.
- Dependencies: central consumer of state/macros from `grutables.h`; depends on GRU handle ops from `gruhandles.h`, UV topology helpers, MMU notifier registration, and VMA remapping primitives.
- Integration role: this is the driver’s main runtime allocator and scheduler for GRU contexts, bridging process VM usage to physical GRU chiplets and their hardware CCH/CBR/DSR resources.
- Risks: multi-lock logic is nontrivial (`gs_lock`, `gs_asid_lock`, per-GTS mutex, blade locks, kernel-context semaphore); context stealing intentionally races using trylocks; save/restore correctness depends on CBE flush ordering; fault path may sleep/retry and can repeatedly steal contexts under pressure.
- Study notes: kernel contexts are treated specially throughout (`is_kernel_context()`), especially for interrupts and unload semantics; ASID management uses generation numbers plus lazy invalidation to avoid scanning all dormant contexts.
