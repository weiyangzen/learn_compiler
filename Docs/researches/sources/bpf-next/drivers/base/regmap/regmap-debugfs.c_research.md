# Research: sources/bpf-next/drivers/base/regmap/regmap-debugfs.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-debugfs.c`
- Purpose/integration: builds the regmap `debugfs` surface under a global `regmap` root, exposing `name`, `range`, `registers`, `access`, per-range files, and cache toggles. Core pieces are `regmap_read_debugfs()`, offset-cache helpers (`regmap_debugfs_get_dump_start()`, `regmap_next_readable_reg()`), and lifecycle hooks `regmap_debugfs_init()`, `regmap_debugfs_exit()`, `regmap_debugfs_initcall()`, all depending on `struct regmap` internals from `internal.h`, `debugfs`, list/rbtree APIs, and regmap access predicates.
- Risks/study notes: hidden/precious/unreadable registers are intentionally suppressed, so file offsets do not map linearly without the `debugfs_off_cache`; cache correctness and lock coverage (`cache_lock`, early-list mutex) matter. Write paths are compile-time disabled by default because they can taint the kernel and disturb live hardware/cache state; the `cache_only`/`cache_bypass` debugfs writes explicitly override normal driver policy.
