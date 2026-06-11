# Research: sources/bpf-next/drivers/power/supply/max77650-charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max77650-charger.c`
Purpose: simple charger/power-input driver for MAX77650/MAX77651, implemented as a platform child of the PMIC/MFD and exported as a USB-type `power_supply`. `struct max77650_charger_data` only needs the parent `regmap`; policy is minimal: program optional DT-selected input voltage/current limits, watch charger/CHGIN IRQs, and enable or disable charging based on CHGIN status. Core logic sits in `max77650_charger_check_status()` and property reads in `max77650_charger_get_property()`, decoding `STAT_CHG_B` into `STATUS`, `ONLINE`, and `CHARGE_TYPE`. Integration depends on the parent MFD register definitions and named platform IRQ resources.

Risks/study notes: the `MAX77650_CHGIN_OKAY` constant is `0x11` while `CHGIN_DETAILS_BITS()` returns only a 2-bit extracted field, so that comparison is suspicious from the visible code. `MAX77650_CHARGER_CHG_CHARGING(_reg)` checks `> 1` on a masked bit value, which makes charging detection look fragile and worth verifying against the hardware bit layout.
