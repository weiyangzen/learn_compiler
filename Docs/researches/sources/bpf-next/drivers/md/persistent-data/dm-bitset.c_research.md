# Research: sources/bpf-next/drivers/md/persistent-data/dm-bitset.c

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-bitset.c`
- Purpose: persistent bitset wrapper over `dm_array`, storing 64 bits per array entry with a one-word mutable cache.
- Important symbols/configuration: `BITS_PER_ARRAY_ENTRY`, `bitset_bvt`, `dm_disk_bitset_init()`, `dm_bitset_new/resize/flush/set/clear/test`, and bitset cursor helpers.
- Dependencies: reuses `dm_array` for storage and copy-on-write updates; relies on kernel bit operations over a cached `uint64_t`.
- Integration role: offers a specialized compact structure for boolean metadata, trading exact bounds checking on the final partial word for simpler storage.
- Risks: the header warning is real: out-of-range bits inside the last stored 64-bit word are not detected. Read operations can force cache flushes and thus change root identity. Mutations are not durable until `dm_bitset_flush()` or an operation that flushes the cached word.
- Study notes: `get_array_entry()` is the core cache-coherency path. `new_root` outputs matter even for reads because switching array words may flush dirty cached state.
