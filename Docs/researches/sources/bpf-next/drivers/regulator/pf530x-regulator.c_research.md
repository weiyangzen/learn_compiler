# Research: sources/bpf-next/drivers/regulator/pf530x-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pf530x-regulator.c`
- Purpose: simple single-regulator I2C driver for PF5300/PF5301/PF5302 family, exposing only `SW1`.
- Important symbols: `pf530x_identify()` decodes family, device ID, revision, metal layer, and program IDs; `pf530x_get_status()` and `pf530x_get_error_flags()` map PMIC status bits to regulator core status/error APIs.
- Dependencies/integration: standard `devm_regmap_init_i2c()`, regulator core linear-range helpers, OF match for `nxp,pf5300`, I2C IDs for `pf5300/pf5301/pf5302`.
- Configuration behavior: regulator descriptor uses linear range `500000..1200000`? actually `500000 + 140 * 5000` up to `1.2V`; bypass is controlled via `SW1_CTRL2`; probe requires regulator init data from the device node itself.
- Risks: visible OF table only matches `nxp,pf5300`, while `pf5301`/`pf5302` are only in the I2C ID table, so DT-based instantiation for those variants is not visible here. The driver also assumes the PMIC node doubles as the regulator node.
- Study notes: unlike older PMIC drivers, this one uses regulator status/error callbacks instead of notifier-only IRQ reporting.
