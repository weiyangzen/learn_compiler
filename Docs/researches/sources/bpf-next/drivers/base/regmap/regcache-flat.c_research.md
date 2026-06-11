# Research: sources/bpf-next/drivers/base/regmap/regcache-flat.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/regmap/regcache-flat.c`
- Purpose: dense flat-array cache backend, with both legacy “flat” and sparse-validity variants.
- Important symbols: `struct regcache_flat_data { valid bitmap; data[]; }`; lifecycle `regcache_flat_init()/exit()/populate()`; readers `regcache_flat_read()` and sparse `regcache_flat_sparse_read()`; writer `regcache_flat_write()`; invalidation `regcache_flat_drop()`; exported backend descriptors `regcache_flat_ops` and `regcache_flat_sparse_ops`.
- Dependencies: `internal.h`, bitmap helpers, `map->reg_stride_order`, `map->max_register`, reg defaults/default callback population.
- Integration role: simplest cache choice for compact, stride-regular register spaces where direct indexing is cheap.
- Risks: requires nonnegative `reg_stride_order` and `max_register_is_set`; legacy `flat` read ignores validity and warns once, meaning zero-filled cache can silently masquerade as real register values; memory cost scales with full addressable range, not populated registers.
- Study notes: sparse variant changes only read/drop semantics, not storage shape; default-callback population fills holes left by explicit defaults.
