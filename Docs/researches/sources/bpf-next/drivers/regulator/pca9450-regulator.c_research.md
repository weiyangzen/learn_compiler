# Research: sources/bpf-next/drivers/regulator/pca9450-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/pca9450-regulator.c`
- Purpose: NXP PCA9450-family PMIC regulator driver over I2C, supporting multiple chip variants, DVS-capable bucks, LDOs, interrupt logging, restart handling, and DT-driven PMIC power/reset policy programming.
- Important symbols: `struct pca9450_regulator_desc` embeds `regulator_desc` plus `pc9450_dvs_config`; variant descriptor arrays `pca9450a_regulators[]`, `pca9450bc_regulators[]`, and `pca9451a_regulators[]` define the rail inventory; `pca9450_set_dvs_levels()` parses `nxp,dvs-run-voltage` and `nxp,dvs-standby-voltage`.
- Custom behavior: buck mode maps AUTO/PWM through `pca9450_map_mode()` and `pca9450_buck_{set,get}_mode()`; LDO5 reads/writes either `_H` or `_L` control register depending on `sd-vsel` GPIO state or `nxp,sd-vsel-fixed-low`; probe clears `BUCK123_PRESET_EN` so DVS registers take effect.
- Dependencies/integration: uses `regmap` over I2C, optional IRQ, optional GPIO for LDO5 SD_VSEL sensing, and a restart sys-off handler that writes the PMIC reset command. DT also configures watchdog/reset/debounce/power-step behavior in `pca9450_of_init()`.
- Risks: DT property parsing is strict and returns `-EINVAL` for unsupported numeric values; one property name stands out as `npx,pmic-rst-b-debounce-ms` while neighboring properties use `nxp,...`, which is worth checking against bindings; fault IRQs only log warnings and do not propagate regulator notifier events.
- Study notes: the most interesting pieces are variant selection by device ID nibble, per-buck DVS programming via `of_parse_cb`, and the LDO5 dual-register selection logic.
