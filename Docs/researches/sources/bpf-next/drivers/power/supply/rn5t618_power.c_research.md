# Research: sources/bpf-next/drivers/power/supply/rn5t618_power.c

Source group: `group-003109-b1ddf4c7bba8`
Grouped report: `Docs/researches/groups/group-003109-b1ddf4c7bba8_research.md`

## `sources/bpf-next/drivers/power/supply/rn5t618_power.c`
- Purpose: RICOH RN5T618/RC5T619 power driver exposing separate battery, USB, and adapter `power_supply` devices with current-limit control and fuel-gauge reads.
- Important symbols/config: `struct rn5t618_power_info`; charger-state constants (`CHG_STATE_*`); current conversion macros `TO_CUR_REG`/`FROM_CUR_REG`; `rn5t618_battery_read_doublereg()` retries 16-bit reads to avoid races while registers are updating.
- Dependencies/integration: uses the RN5T618 MFD `regmap`, optional IIO channels `vusb` and `vadp`, and regmap IRQ translation (`RN5T618_IRQ_CHG`) for change notification.
- Risks: helpers for battery voltage/current/temp/time rely on raw register formulas with little validation beyond sentinel `65535` for TTE/TTF; battery charge-current setter rejects `>= CHG_MAX_CUR`, so the nominal maximum cannot be programmed exactly; USB type reporting is only available for `RC5T619`.
- Study notes: the three PSYs are mostly thin views over shared hardware state. Battery status interpretation is centralized in `rn5t618_decode_status()`, while USB/ADP online status comes from the high bits of `RN5T618_CHGSTATE`.
