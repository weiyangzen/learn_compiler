# Research: sources/bpf-next/drivers/pinctrl/berlin/berlin-bg2cd.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/berlin-bg2cd.c`
Purpose: SoC data driver for Marvell Berlin BG2CD with separate SoC and system-manager group tables. Important symbols: `berlin2cd_soc_pinctrl_groups[]` contains known muxes for the early groups and many `BERLIN_PINCTRL_FUNCTION_UNKNOWN` placeholders later; `berlin2cd_sysmgr_pinctrl_groups[]` is entirely unknown placeholders; match data selects between `marvell,berlin2cd-soc-pinctrl` and `...-system-pinctrl`. Integration role: plugs BG2CD-specific tables into the generic Berlin core. Risks: large unknown regions mean DT coverage and future maintenance depend on external hardware docs; consumers cannot rely on missing/unknown modes being validated here beyond generic bounds. Study notes: probe path is identical to BG2 and inherits syscon-regmap access from `berlin.c`.
