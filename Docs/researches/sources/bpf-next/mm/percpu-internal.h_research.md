# Research: sources/bpf-next/mm/percpu-internal.h

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/percpu-internal.h`
- **Purpose:** Internal data structures and helpers for the percpu allocator, covering chunk metadata, optional per-object extensions, and optional allocator statistics.
- **Important symbols/config:** `struct pcpu_block_md` stores fragmentation/contiguity hints for bitmap blocks; `struct pcpu_chunk` is the core allocator object with maps, page population state, offsets, and optional `obj_exts`; `need_pcpuobj_ext()` enables per-object metadata when memcg kmem accounting or alloc profiling is active.
- **Dependencies:** Tied to percpu core constants (`PCPU_BITMAP_BLOCK_SIZE`, `PCPU_MIN_ALLOC_SIZE`), memcg, possible CPU count, and optional `CONFIG_PERCPU_STATS`.
- **Integration role:** Serves as the shared private contract for backend allocators (`percpu-km.c`, `percpu-vm.c`) and debugging/statistics code.
- **Risks:** Many helpers assume `pcpu_lock` is held and enforce that with lockdep; object-size accounting scales by `num_possible_cpus()`, so misreading `pcpu_obj_full_size()` can under/overestimate charged memory.
- **Study notes:** The stats helpers are compiled out cleanly when `CONFIG_PERCPU_STATS` is disabled, so callers can be unconditional. `populated[]` is a flexible bitmap tail for per-page backing state.
