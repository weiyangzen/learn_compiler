# Research: sources/bpf-next/include/linux/mfd/wm831x/pmu.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm831x/pmu.h`
- Purpose: bitfield definitions for WM831x PMU-facing power-state, charger, backup charger, and system-status registers.
- Important symbols: power-state bits like `WM831X_CHIP_ON`, `WM831X_CHIP_SLP`, `WM831X_USB_ILIM`; charger control/status fields including `WM831X_CHG_ENA`, `WM831X_CHG_ITERM`, `WM831X_CHG_VSEL`, `WM831X_CHG_STATE_MASK`; backup charger controls such as `WM831X_BKUP_CHG_ENA` and `WM831X_BKUP_CHG_ILIM_MASK`.
- Important configuration: charger status has named encoded states (`OFF`, `TRICKLE`, `FAST`, overtemperature variants, `DEFECTIVE`) using `WM831X_CHG_STATE_SHIFT`; system status exposes source presence bits (`PWR_WALL`, `PWR_USB`, `PWR_SRC_BATT`) and thermal warning state.
- Dependencies/integration: intended for battery, charger, power-supply, and system power-management code layered on the WM831x core register API.
- Risks: several fields are encoded bit ranges rather than one-hot flags, so direct equality tests must mask and shift properly; charger-related pdata in `pdata.h` likely maps onto these fields, but no conversion tables are visible here.
- Study notes: this header separates control registers from observable status cleanly, making it useful to trace policy vs telemetry paths when reading charger/PMU driver code.
