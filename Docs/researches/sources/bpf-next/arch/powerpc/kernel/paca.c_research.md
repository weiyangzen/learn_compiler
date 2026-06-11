# Research: sources/bpf-next/arch/powerpc/kernel/paca.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/paca.c`
- Purpose: early allocation and initialization of per-CPU area (`paca`) structures and associated shared hypervisor data on PPC64.
- Important symbols/config: `alloc_paca_data()`, `allocate_paca_ptrs()`, `allocate_paca()`, `initialise_paca()`, `setup_paca()`, `free_unused_pacas()`. Optional companions: `new_lppaca()` under `CONFIG_PPC_PSERIES`, `new_slb_shadow()` under `CONFIG_PPC_64S_HASH_MMU`.
- Dependencies: memblock early allocator, NUMA early node mapping, PACA/LPPACA/SLB data structures, ultravisor page sharing for secure guests, SPRG register setup.
- Integration role: establishes the core per-CPU runtime anchor used by low-level assembly, exception handling, scheduling, and MMU code very early in boot.
- Risks: boot CPU allocation path temporarily flips memblock bottom-up mode; some allocations are later “ugly fixup” freed depending on radix mode; real-mode accessibility constraints shape allocation limits.
- Study notes: distinguish plain PACA allocation from pSeries `lppaca` sharing and hash-MMU `slb_shadow` support. `setup_paca()` is the architectural handoff point into SPRG/r13 state.
