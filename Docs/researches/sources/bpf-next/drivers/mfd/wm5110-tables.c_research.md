# Research: sources/bpf-next/drivers/mfd/wm5110-tables.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm5110-tables.c`
- Purpose: data-heavy support file for WM5110/Arizona MFD bring-up. It supplies revision-specific register patches, IRQ topology descriptions, register defaults, ADSP memory classification, readable/volatile register policy, and bus-specific `regmap_config`.
- Important symbols/config: `wm5110_patch()` selects `wm5110_reva_patch`/`revb`/`revd`/`reve` from `arizona->rev`; `wm5110_aod`, `wm5110_irq`, and `wm5110_revd_irq` describe normal vs AOD vs rev-D+ IRQ layouts; `wm5110_spi_regmap` uses 32-bit regs plus `pad_bits = 16`, while `wm5110_i2c_regmap` omits pad bits; `WM5110_MAX_REGISTER` bounds regmap access.
- Dependencies/integration: depends on `struct arizona`, regmap/regmap-irq, and the Arizona register/IRQ macro namespace from `<linux/mfd/arizona/...>` plus local `"arizona.h"`. Other WM5110 bus/core code will import the exported patch/IRQ/regmap symbols.
- Risks: very large literal tables and giant whitelist switches are brittle to datasheet or revision changes; revision handling is asymmetric (`case 3` gets `revd`, everything else past rev B falls to `reve`); rev-D IRQs change both mask macros and register count; ADSP memory windows differ by silicon revision, so wrong `rev` means regcache/access policy bugs.
- Study notes: the file is mostly declarative; the logic worth tracking is the coupling between silicon revision, ADSP address windows, IRQ map shape, and regcache readability/volatility rules.
