# Research: sources/bpf-next/drivers/base/regmap/regmap.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap.c`
- Purpose: core regmap implementation for register I/O abstraction, cache coordination, register formatting/parsing, locking, range paging, async writes, and field helpers.
- Important symbols/config: `__regmap_init()` builds `struct regmap` from `regmap_config`/`regmap_bus`; `regmap_write/read/raw/bulk/multi_reg_*`; `_regmap_update_bits()`; `regmap_field_*`; lock backends (`mutex`, `spinlock`, `raw_spinlock`, `hwspinlock`, no-lock); formatters/parsers for 8/16/24/32-bit and packed register/value layouts.
- Dependencies: Linux device model/devres, debugfs hooks, tracepoints from local `trace.h`, regcache API, rbtree for ranged window mappings, hwspinlock, firmware node property endianness, waitqueues/lists for async I/O.
- Integration role: this is the shared plumbing used by bus-specific and driver-specific regmaps; it mediates cache-vs-hardware behavior, register access policies (`writeable/readable/volatile/precious`), page selector windows, and optional async bus write support.
- Risks/study notes: behavior is highly config-driven and easy to misconfigure; several paths depend on exact `reg_bits/val_bits/endianness` combinations; cache semantics (`cache_only`, `cache_bypass`, `defer_caching`) materially change I/O; async writes require bus support and careful completion via `regmap_async_complete()`; range paging rejects writes crossing windows/pages and uses a second work buffer to avoid selector recursion.
