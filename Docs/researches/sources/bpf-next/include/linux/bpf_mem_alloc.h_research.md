# Research: sources/bpf-next/include/linux/bpf_mem_alloc.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf_mem_alloc.h`
- Purpose: internal BPF memory allocator API for fixed-size caches, variable-size allocations, and percpu variants, with optional destructor support.
- Important symbols:
  - `struct bpf_mem_alloc` tracks percpu caches, optional objcg, percpu mode, deferred work, and destructor context.
  - Init paths distinguish fixed-size (`bpf_mem_alloc_init(size != 0)`), variable-size (`size == 0`), generic percpu, and percpu-unit initialization.
  - Allocation/free APIs split into kmalloc-like (`bpf_mem_alloc`, `bpf_mem_free`, `_free_rcu`) and kmem_cache-like (`bpf_mem_cache_alloc/free`, raw free, flagful alloc).
  - `bpf_mem_alloc_set_dtor()` registers object and context destructors.
- Dependencies: compiler types, workqueues, memcg/object-cgroup support via forward declarations.
- Integration role: reusable allocator backing BPF subsystems that need controlled allocation behavior and deferred freeing.
- Risks:
  - API semantics change with `size == 0` vs nonzero.
  - Variable-size percpu allocation is explicitly restricted; callers must use the unit API.
  - Destructor/context lifetimes are asynchronous because freeing can be RCU/deferred.
- Study notes: the header documents intended usage patterns well; implementation details like cache refill and workqueue cleanup are not shown.
