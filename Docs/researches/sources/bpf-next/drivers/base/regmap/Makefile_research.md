# Research: sources/bpf-next/drivers/base/regmap/Makefile

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/regmap/Makefile`
- Purpose: build map for regmap core, cache backends, transport adapters, debugfs, and KUnit pieces.
- Important symbols/configuration: `CFLAGS_regmap.o := -I$(src)` enables trace include behavior; core objects always under `CONFIG_REGMAP` are `regmap.o`, `regcache.o`, `regcache-rbtree.o`, `regcache-flat.o`, `regcache-maple.o`; optional objects are keyed directly to Kconfig symbols.
- Dependencies: tightly coupled to `Kconfig`; `CONFIG_DEBUG_FS` adds `regmap-debugfs.o`; each bus-specific backend compiles only when its symbol is enabled.
- Integration role: documents the regmap subsystem split between common core, cache policies, transport shims, and test-only RAM backends.
- Risks: none in logic, but adding a new backend requires touching both Kconfig and this Makefile.
- Study notes: maple, flat, and rbtree cache implementations are unconditional when `REGMAP` is enabled, reflecting runtime-selectable cache types.
