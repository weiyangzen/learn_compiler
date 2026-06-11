# Research: sources/bpf-next/drivers/regulator/act8865-regulator.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/act8865-regulator.c`
- Unified regulator driver for ACT8600, ACT8846, and ACT8865 PMICs over I2C. It selects one of several descriptor arrays, creates a regmap, registers regulators, optionally exposes ACT8600 charger status, and can install a system power-off hook.
- Important configuration lives in large register maps, `act8865_voltage_ranges[]`, the macro-generated `regulator_desc` arrays, and the `active-semi,vsel-high` DT property, which switches ACT8865 DCDC rails from `VSET1` to `VSET2`.
- Dependencies are the regulator core, `regmap`, I2C, DT match data, platform data fallback (`struct act8865_platform_data`), and for ACT8600 the power-supply subsystem.
- Integration role: `act8865_set_mode()`/`get_mode()` encode different bit-5 semantics for DCDC vs LDO rails; suspend-state helpers program PMIC hibernate behavior; ACT8600 gets a small charger-status power-supply device backed by `ACT8600_APCH_STAT`.
- Risks/quirks: `pm_power_off` support is global and first-come-first-served; `act8865_power_off()` spins forever after writing the off bit; ACT8865 “expert registers” are unlocked only at the end of probe; ACT8600 uses a strict regmap access table while ACT8846/ACT8865 do not.
- Study notes: the descriptor macros are the center of the design; the runtime logic mainly handles family selection, mode semantics, and optional side features.
