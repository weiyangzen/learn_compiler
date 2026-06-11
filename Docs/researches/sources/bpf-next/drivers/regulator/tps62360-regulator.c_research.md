# Research: sources/bpf-next/drivers/regulator/tps62360-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps62360-regulator.c`
Purpose: TPS62360/61/62/63 buck regulator driver with optional GPIO-selected multi-register VSET banks and LRU reuse of preprogrammed voltage slots. Important symbols are `struct tps62360_chip`, `find_voltage_set_register()`, `tps62360_dcdc_set_voltage_sel()`, `tps62360_set_mode()`, and chip-dependent base voltage/range setup in probe; OF flags include `ti,vsel0-state-high`, `ti,vsel1-state-high`, `ti,enable-pull-down`, `ti,enable-vout-discharge`. Dependencies/integration: i2c + regmap + GPIO descriptors + regulator core; optional `vsel0`/`vsel1` GPIOs change behavior from single active register to 4-register bank switching. Risks/study notes: LRU state is purely driver-maintained, so unexpected out-of-band hardware changes would desync cached `curr_vset_vsel[]`; shutdown explicitly re-enables output discharge only when configured.
