# Research: sources/bpf-next/drivers/base/regmap/internal.h

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/regmap/internal.h`
- Purpose: internal regmap subsystem definitions for cache backends, debugfs, async I/O, formatting, RAM-test backends, and the full internal `struct regmap`.
- Important symbols: `struct regmap` fields covering locking mode union, bus ops, async queues, debugfs metadata, register access policy callbacks/tables, cache policy/configuration, raw limits, range tree, and hwspinlock; cache backend contract `struct regcache_ops`; formatting contract `struct regmap_format`; range selector `struct regmap_range_node`; bitfield helper `struct regmap_field`; utility inlines like `regmap_name()`, `regmap_get_offset()`, `regcache_get_index_by_order()`.
- Dependencies: public `linux/regmap.h`, device core, fs/debugfs if enabled, wait queues, RB tree, hwspinlock, lockdep.
- Integration role: shared private ABI between regmap core and backend files in this directory; many layout details here are assumed by all cache implementations.
- Risks: large internal struct with many feature combinations; lock union means callers must respect chosen lock flavor; pointer arithmetic helpers assume byte-addressable arithmetic on `void *`, following kernel GNU C extensions.
- Study notes: `regcache_*` declarations here define the backend plug-in surface; RAM backends are explicitly marked as test-only.
