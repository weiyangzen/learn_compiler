# Research: sources/bpf-next/drivers/regulator/rtq6752-regulator.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/rtq6752-regulator.c`
- Purpose: I2C regulator driver for Richtek RTQ6752 exposing two rails, `rtq6752-pavdd` and `rtq6752-navdd`, through the regulator core.
- Key symbols/config: `rtq6752_priv` tracks `regmap`, optional `enable_gpio`, mutex, and shared `enable_flag`; `rtq6752_set_vdd_enable()/disable()` gate chip power, switch regcache between live/cache-only modes, and only drop the external enable when both rails are off; descriptors use linear 5.0V + 50mV steps (`RTQ6752_VOUT_NUM=47`), shared enable register `RTQ6752_REG_CHSWITCH`, active-discharge bits in `RTQ6752_REG_OPTION1`.
- Dependencies/integration/risk notes: depends on `i2c`, `regmap`, `gpio_desc`, and regulator regmap helpers; probe assumes EN defaults high and initializes soft-start delay registers to minimum via `rtq6752_init_device_properties()`; notable risks are shared-power sequencing bugs if `enable_flag` desynchronizes, minimal fault reporting (`REGULATOR_ERROR_REGULATION_OUT` only), and implicit reliance on regcache state around external GPIO power cycling.
