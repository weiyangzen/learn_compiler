# Research: sources/bpf-next/drivers/md/dm-vdo/int-map.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/int-map.c`
- Purpose: integer-key to pointer map using single-threaded Hopscotch hashing with open addressing and neighborhood-local collision chains.
- Important symbols/config:
  - Tuning constants: `DEFAULT_CAPACITY`, `NEIGHBORHOOD`=255, `MAX_PROBES`=1024, `DEFAULT_LOAD`=75.
  - Core structs: packed `struct bucket` with `first_hop`, `next_hop`, `key`, `value`; `struct int_map`.
  - Hashing: `mix()`, `hash_key()`, `select_bucket()`.
  - Collision handling: `insert_in_hop_list`, `search_hop_list`, `find_empty_bucket`, `move_empty_bucket`, `find_or_make_vacancy`.
  - Growth: `resize_buckets()` rehashes everything into 1.5x capacity.
- Dependencies/integration:
  - Uses VDO alloc/log/assert helpers, `numeric.h` not directly referenced here despite inclusion.
  - Reused elsewhere for bio merge tracking, logical LBN operation tracking, and physical PBN lock tracking.
- Risks:
  - No internal locking; callers must serialize access.
  - `struct bucket` is `__packed`; this saves space but may reduce alignment efficiency.
  - Resize is expensive and latency-spiky; comment explicitly calls that out.
  - `vdo_int_map_put()` rejects `NULL` values, so consumers use presence/absence via non-NULL pointer discipline.
- Study notes:
  - Hop lists are sorted by relative offset, encoded as biased `u8` offsets; no wraparound neighborhoods because extra tail buckets are allocated.
  - `select_bucket()` uses multiply-and-shift scaling instead of modulus.
