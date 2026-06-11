# Research: sources/bpf-next/drivers/regulator/bcm590xx-regulator.c

Source group: `group-003122-19bc1d93d0d8`
Grouped report: `Docs/researches/groups/group-003122-19bc1d93d0d8_research.md`

## `sources/bpf-next/drivers/regulator/bcm590xx-regulator.c`
- Purpose: platform regulator driver for Broadcom BCM59054/BCM59056 PMICs. It builds static regulator descriptors for each chip revision and registers them against the parent MFD regmaps.
- Important symbols/configuration: `enum bcm590xx_reg_type`, `struct bcm590xx_reg_data`, `struct bcm590xx_reg`; ops tables split by capability (`bcm590xx_ops_ldo`, `_ldo_novolt`, `_dcdc`, `_vbus`); descriptor macros (`BCM590XX_LDO_DESC`, `BCM590XX_SR_DESC`) encode register layout, enable polarity, and voltage selection masks. Chip variants are represented by large static arrays: `bcm59056_regs`, `bcm59054_regs`, and `bcm59054_a1_regs`.
- Dependencies: Linux regulator core/regmap helpers, parent `struct bcm590xx` from `linux/mfd/bcm590xx.h`, DT matching through `of_match` and `regulators_node`.
- Integration role: `bcm590xx_probe()` selects the descriptor table from `pmu_id` and `rev_analog`, routes each regulator to primary or secondary regmap, and registers all rails via `devm_regulator_register()`.
- Risks: mostly table-driven, so correctness depends on register constants and voltage tables being exact. BCM59054 A1 only differs in VSR ranges; using the wrong table would silently misprogram voltage selectors. `enable_is_inverted = true` on many rails is easy to mishandle during future edits.
- Study notes: this file is almost entirely data modeling. The main logic worth tracing is chip/revision selection plus `regmap` choice per rail.
