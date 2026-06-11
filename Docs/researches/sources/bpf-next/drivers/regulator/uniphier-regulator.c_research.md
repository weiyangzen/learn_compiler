# Research: sources/bpf-next/drivers/regulator/uniphier-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/uniphier-regulator.c`
- Purpose: very small MMIO/regmap-backed regulator controller for UniPhier USB3 VBUS power switching, with per-SoC clock/reset requirements.
- Key symbols/config: `struct uniphier_regulator_soc_data` selects clocks, resets, one `regulator_desc`, and one `regmap_config`; the only exposed rail is `vbus`, enabled by writing `USB3VBUS_REG_EN | USB3VBUS_REG`.
- Integration, risks, study notes: probe maps one MMIO region, bulk-enables listed clocks, deasserts resets, creates an MMIO regmap, then registers a single regulator using DT init data; removal reasserts resets and disables clocks; study focus is mostly on the resource bring-up/tear-down path since voltage selection/current limiting are absent.
