# Research: sources/bpf-next/drivers/mfd/ene-kb3930.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/ene-kb3930.c`
- Purpose: I2C MFD core for the ENE KB3930 embedded controller, with EC RAM regmap access and optional system power-off/restart integration.
- Important symbols/config: custom regmap callbacks tunnel EC RAM reads/writes through `EC_RAM_IN/OUT` and `EC_DATA_IN`; `ariel_ec_cells[]` adds LED and power children for model `'J'`; power control toggles two GPIOs in `kb3930_off()`.
- Dependencies/integration: depends on SMBus word transactions, optional `off-gpios` plus `system-power-controller` DT property, and global restart / `pm_power_off` hooks.
- Risks: uses global singleton `kb3930_power_off` and global power-off hooks, so multi-device scenarios are not modeled; power-off/restart path loops forever bit-banging GPIOs and assumes the EC will eventually take over.
- Study notes: only Dell Ariel model `'J'` is accepted; other EC models are rejected before child creation.
