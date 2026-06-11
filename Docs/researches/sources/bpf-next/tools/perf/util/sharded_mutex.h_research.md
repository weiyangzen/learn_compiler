# Research: sources/bpf-next/tools/perf/util/sharded_mutex.h

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/sharded_mutex.h`
- Purpose: declares the sharded mutex abstraction and its hash-to-lock lookup helper.
- Important symbols/config: `struct sharded_mutex { unsigned int cap_bits; struct mutex mutexes[]; }`; `sharded_mutex__get_mutex()` uses `hash_bits(hash, sm->cap_bits)` to choose a shard.
- Dependencies: `mutex.h` for lock type and `hashmap.h` for `hash_bits`.
- Integration role: exposes a compact synchronization API to callers that already have a stable hash value for the protected object.
- Risks: correctness depends on callers using a well-distributed/stable hash; choosing too few shards increases contention; `cap_bits` encodes capacity indirectly, so external code must not assume arbitrary array lengths.
- Study notes: the header comment is the main contract: this is a memory/performance tradeoff, not a semantic equivalent of per-object locking.
