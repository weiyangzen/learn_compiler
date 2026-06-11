# Research: sources/bpf-next/drivers/regulator/bd718x7-regulator.c

Source group: `group-003122-19bc1d93d0d8`
Grouped report: `Docs/researches/groups/group-003122-19bc1d93d0d8_research.md`

## `sources/bpf-next/drivers/regulator/bd718x7-regulator.c`
- Purpose: regulator driver for ROHM BD71837 and BD71847 PMICs, supporting SW-controlled versus PMIC-HW-controlled enable modes, DVS rails, pickable ranges, and UVP/OVP control.
- Important symbols/configuration: the `BD718XX_OPS` macro emits paired ops tables for SW control and HW-state control. `always_enabled_by_hwstate()` / `never_enabled_by_hwstate()` model regulators whose enable state is owned by PMIC run-level logic. Voltage-change helpers `voltage_change_prepare()` and `voltage_change_done()` temporarily mask LDO power-good monitoring during upward voltage changes. `struct bd718xx_regulator_data` combines descriptor, DVS config, initial control-register handoff (`init`), and extra initialization writes. `get_special_regulators()` parses DT for `rohm,no-regulator-enable-control` and feedback-loop scaling properties.
- Dependencies: ROHM BD718x7 MFD definitions, regulator framework including pickable linear ranges, regmap, DT.
- Integration role: `bd718xx_probe()` unlocks PMIC registers, optionally changes reset target away from SNVS, selects the chip-specific regulator table and ops arrays, parses DT for HW-controlled rails and feedback scaling, registers regulators, then flips SEL bits to hand control from PMIC state machine to software where allowed.
- Risks: this driver mutates global regulator descriptor data for DT-specific feedback scaling, and the comment explicitly acknowledges this is unsafe if multiple PMIC instances share the same tables. The SW/HW control split is behaviorally important: taking a rail under SW control can break suspend-state expectations if the PMIC state machine was supposed to own it. Protection masking around voltage changes is timing-sensitive and uses a fixed `msleep(1)`.
- Study notes: the key design idea is not just voltage programming but ownership transfer between PMIC run-level hardware and Linux. The DT properties materially change the ops bound to a rail.
