# Research: sources/bpf-next/lib/stackdepot.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/stackdepot.c`
- Purpose: deduplicated storage for stack traces, indexed by compact handles, with optional reference-counted lifetime and freelist reuse.
- Important symbols: boot/init paths `stack_depot_early_init()` / `stack_depot_init()`, save/fetch/put APIs, internal pool management (`depot_init_pool`, `depot_pop_free_pool`, `depot_alloc_stack`), hash lookup `find_stack()`, and handle bit helpers.
- Dependencies/config: heavy interaction with `jhash2`, RCU lists, raw spinlocks, refcounting, memblock/kvalloc, KASAN/KMSAN, debugfs, and boot params `stack_depot_disable` / `stack_depot_max_pools`.
- Integration role: shared infrastructure for sanitizers, memory debugging, and any subsystem that wants compact deduplicated stack ownership records.
- Risks: concurrency is the main complexity: lockless lookup + locked insertion, RCU-safe removal, freelist reuse only after grace-period polling, and different behavior for persistent vs refcounted records. NMI/non-spinning callers can fail to insert and fall back to best effort.
- Study notes: separate the model into three parts: hash table of unique records, pool allocator for backing memory, and refcount/freelist lifecycle. The handle encodes pool index plus aligned offset, so record placement is part of the ABI.
