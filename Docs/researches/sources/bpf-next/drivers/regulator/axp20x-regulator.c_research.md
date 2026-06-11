# Research: sources/bpf-next/drivers/regulator/axp20x-regulator.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/axp20x-regulator.c`
- Multi-family regulator driver for many X-Powers PMICs: AXP20x/22x/313A/717/803/806/809/813/15060. It is heavily table-driven, with per-family descriptor arrays plus common helpers for ramp delay, DCDC frequency, work mode, and polyphase handling.
- Important symbols/configuration: descriptor macros (`AXP_DESC*`), family-specific `regulator_desc` arrays, `axp20x_set_dcdc_freq()`, `axp20x_set_dcdc_workmode()`, `axp20x_is_polyphase_slave()`, and the AXP209 LDO3 soft-start quirk in `axp20x_regulator_enable_regmap()`.
- Dependencies are the AXP MFD core (`struct axp20x_dev`, variant IDs, register defines), regmap, regulator core, and DT properties such as `x-powers,dcdc-freq`, `x-powers,dcdc-workmode`, and `x-powers,drive-vbus-en`.
- Integration role: probe chooses the family table from the parent PMIC variant, optionally configures global DCDC frequency, skips regulators that are polyphase slaves, fixes up supply names for internally chained rails based on DT `regulator-name`, and can register an extra `drivevbus` pseudo-regulator on supported parts.
- Risks/quirks: this is a high-complexity compatibility file with many variant-specific exceptions; some regulators are deliberately skipped (`AXP813_FLDO3`, polyphase slaves); DT parsing errors for DCDC frequency are logged but otherwise probe continues; supply-name fixups depend on registration order and DT names read from earlier regulators.
- Study notes: for study, separate the file into three layers: common ops/helpers, per-family descriptor tables, and probe-time family/quirk logic.
