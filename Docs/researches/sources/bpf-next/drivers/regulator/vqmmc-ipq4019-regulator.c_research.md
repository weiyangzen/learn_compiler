# Research: sources/bpf-next/drivers/regulator/vqmmc-ipq4019-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/vqmmc-ipq4019-regulator.c`
- Purpose: exposes the IPQ4019 SD/MMC I/O LDO selector as a simple voltage regulator named `vmmcq`.
- Key symbols/config: voltage table is fixed to `{1.5V, 1.8V, 2.5V, 3.0V}`; ops are table-based with regmap-backed selector get/set; the descriptor hardcodes `vsel_reg = 0` and `vsel_mask = 0x3`.
- Integration, risks, study notes: probe requires DT init data, maps one MMIO resource, wraps it in a 32-bit regmap, and registers the regulator; there are no enable/disable callbacks, so this driver is purely about selecting one of four voltage states.
