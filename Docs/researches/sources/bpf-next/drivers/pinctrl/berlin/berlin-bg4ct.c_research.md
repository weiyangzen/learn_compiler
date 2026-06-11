# Research: sources/bpf-next/drivers/pinctrl/berlin/berlin-bg4ct.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/berlin-bg4ct.c`
Purpose: SoC data driver for Marvell Berlin4CT, split across SoC, AVIO, and system-manager pinctrl domains. Important symbols: three `berlin_pinctrl_desc` instances back three compatible strings; unlike older Berlin variants, `berlin4ct_pinctrl_probe()` manually ioremaps resource 0, builds a `regmap_config`, and calls `berlin_pinctrl_probe_regmap()`. Dependencies/integration: shared Berlin core plus `REGMAP_MMIO`; each controller instance is backed by its own MMIO regmap instead of parent syscon lookup. Risks: `rmconfig->max_register = resource_size(res)` may expose inclusive/exclusive boundary assumptions to regmap; mux tables are large and many functions share pins with board-specific debug modes. Study notes: this file demonstrates the alternate Berlin integration pattern when the register block is directly owned rather than inherited from syscon.
