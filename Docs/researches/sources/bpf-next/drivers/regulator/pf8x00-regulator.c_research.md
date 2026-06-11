# Research: sources/bpf-next/drivers/regulator/pf8x00-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pf8x00-regulator.c`
- Purpose: I2C regulator driver for PF8100/PF8121A/PF8200, registering 4 LDOs, 7 bucks, and `vsnvs`.
- Important symbols: `pf8x00_regs_data[]` is the full descriptor table built by macros; `pf8x00_of_parse_cb()` handles per-regulator DT tuning; `pf8x00_suspend_enable()/set_suspend_voltage()` implement standby control.
- Dependencies/integration: uses regmap over I2C, regulator core current-limit helpers, OF properties `nxp,ilim-ma` and `nxp,phase-shift`, and compatible strings `nxp,pf8100`, `nxp,pf8121a`, `nxp,pf8200`.
- Configuration behavior: bucks 1-6 use linear ranges and programmable current limits; buck7 uses a voltage table; `nxp,ilim-ma` is explicitly deprecated in favor of `regulator-max-microamp`.
- Risks: `pf8x00_regs_data[]` is mutable global state, and `suspend_voltage_cache` lives inside it, so multiple PMIC instances would share cached suspend voltages and descriptor mutations. That is not per-device safe.
- Study notes: the OF parse callback is the key integration point; current-limit and phase shift are applied during regulator registration, not lazily later.
