# Research: sources/bpf-next/drivers/memory/omap-gpmc.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/omap-gpmc.c`
- Purpose: TI GPMC core driver covering chip-select allocation, timing computation/programming, child-device DT probing, NAND/OneNAND support hooks, wait-pin GPIO/IRQ exposure, and suspend context save/restore.
- Important symbols/config: global controller state around `gpmc_base`, `gpmc_cs[]`, `gpmc_mem_root`; exported APIs `gpmc_cs_request()`, `gpmc_cs_free()`, `gpmc_cs_set_timings()`, `gpmc_calc_timings()`, `gpmc_omap_get_nand_ops()`, `gpmc_omap_onenand_set_timings()`; DT child path is `gpmc_probe_generic_child()`.
- Dependencies/integration: combines platform driver, DT child population, GPIO chip, IRQ domain, runtime PM, CPU PM notifier, and NAND-specific exported register maps.
- Risks/study notes: `gpmc_cs_set_reserved()` ignores its `reserved` argument and always sets the reserved flag, so `gpmc_cs_free()` does not actually clear reservation state; the timing path mixes ps and ns with compatibility conversions and several `TODO`/legacy comments; the file is highly stateful and globally shared, so ordering and rollback bugs matter.
