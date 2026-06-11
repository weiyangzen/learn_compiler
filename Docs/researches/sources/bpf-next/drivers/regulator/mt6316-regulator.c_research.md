# Research: sources/bpf-next/drivers/regulator/mt6316-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6316-regulator.c`
- Purpose: newer SPMI regulator driver for MT6316 variants, supporting 2-phase, 3-phase, and 4-phase packaging/topology variants with set/clear enable registers and 9-bit big-endian voltage selectors.
- Important symbols/config: `mt6316_be9_to_cpu()` / `mt6316_cpu_to_be9()` convert the unusual selector encoding; `MT6316_BUCK` builds each descriptor with shared mode and LP-control metadata; compatible strings select one of three regulator group layouts.
- Dependencies/integration: uses `devm_regmap_init_spmi_ext()`, standard linear-voltage helpers, custom enable/disable functions using `EN_SET_OFFSET`/`EN_CLR_OFFSET`, and reads `MT6316_CHIP_ID` twice because the first access is expected to wake the PMIC.
- Risks/study notes: the nonstandard 9-bit selector format is the key detail. Mode handling mirrors newer MediaTek PMICs: FAST via a modeset bit, IDLE via a low-power bit, NORMAL by clearing one or the other. The driver does not define a `regulators_node`, so it relies on per-regulator `of_match` only.
