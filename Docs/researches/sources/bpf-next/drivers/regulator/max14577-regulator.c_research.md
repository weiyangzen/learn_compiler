# Research: sources/bpf-next/drivers/regulator/max14577-regulator.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/max14577-regulator.c`
Maxim MAX14577/MAX77836 regulator driver spanning a charger current regulator, safeout, and on MAX77836 two extra LDOs. The core special cases are `max14577_reg_is_enabled()` checking both control and status bits for the charger, current-limit translation through `maxim_charger_currents[]`, and `max14577_get_regmap()` selecting between the MUIC/charger regmap and a separate PMIC regmap on MAX77836. It depends on MFD helper functions/macros from the Maxim core and on platform data carrying per-regulator init data/OF nodes; integration is one platform child registering a variant-dependent descriptor array. Risks: the charger path is asymmetric with custom enable-state logic and current-limit encoding, and correct operation on MAX77836 depends on picking the right regmap per regulator ID.
