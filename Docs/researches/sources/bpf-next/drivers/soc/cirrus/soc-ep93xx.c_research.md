# Research: sources/bpf-next/drivers/soc/cirrus/soc-ep93xx.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/cirrus/soc-ep93xx.c`
- Purpose: EP93xx system-controller driver that registers SoC metadata and spawns auxiliary devices for pinctrl, clock, and reset using a shared software-unlock-aware regmap wrapper.
- Important symbols: `ep93xx_regmap_write()`/`ep93xx_regmap_update_bits()` perform the mandatory `0xAA` SWLOCK write; `ep93xx_adev_alloc()` packages `map`, `base`, lock, and callbacks into `struct ep93xx_regmap_adev`; `ep93xx_syscon_probe()` registers SoC info and auxiliary controllers.
- Dependencies/integration: depends on syscon/regmap, DT match data for model selection, `linux/soc/cirrus/ep93xx.h` types/macros, and auxiliary bus registration. `pinctrl_names[]` is indexed by `enum ep93xx_soc_model`.
- Risks: auxiliary registration failures are logged but do not abort probe; correctness depends on model enum values aligning with `pinctrl_names[]`; SoC revision decoding is table-driven and returns `"unknown"` for unmapped revisions.
- Study notes: revision `E2` selects a different clock auxiliary device name (`clk-ep93xx.e2`) because SSP clock behavior changes.
