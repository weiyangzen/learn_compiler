# Research: sources/bpf-next/drivers/pinctrl/berlin/berlin-bg2.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/berlin-bg2.c`
Purpose: SoC data driver for Marvell Berlin BG2, describing mux groups for the SoC pinctrl block and system-manager pinctrl block. Important symbols: `berlin2_soc_pinctrl_groups[]` and `berlin2_sysmgr_pinctrl_groups[]` are dense tables of `BERLIN_PINCTRL_GROUP` entries with offset/bit-width/lsb plus mux-value-to-function mappings; `berlin2_pinctrl_match[]` ties compatible strings to the corresponding descriptors; probe delegates fully to `berlin_pinctrl_probe()`. Dependencies/integration: consumes `berlin.h` macros and the shared Berlin core; uses parent syscon regmap via the common probe path. Risks: some groups intentionally list duplicate muxvals under two function names (for DT convenience), and `G14` is marked unknown, so consumer DTs must not assume semantic completeness. Study notes: this file is pure declarative hardware data plus minimal platform_driver glue.
