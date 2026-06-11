# Research: sources/bpf-next/tools/perf/util/sharded_mutex.c

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/sharded_mutex.c`
- Purpose: allocates and destroys a pool of mutexes indexed by hash rather than storing one mutex per object.
- Important symbols/config: `sharded_mutex__new()` rounds requested shard count up to a power of two and initializes all mutexes; `sharded_mutex__delete()` destroys each mutex then frees the flexible-array object.
- Dependencies: `sharded_mutex.h`, `malloc/free`, and underlying `mutex_init` / `mutex_destroy`.
- Integration role: low-memory locking primitive for data structures that can tolerate lock collisions by hashing objects into a shared mutex array.
- Risks: collisions serialize unrelated objects; `num_shards == 0` still yields a single shard because the round-up loop leaves `bits == 0`; no null guard in delete.
- Study notes: the allocation pattern depends on the header’s flexible array member layout; actual shard selection happens in the inline helper from the header.
