# Research: sources/bpf-next/drivers/power/supply/sbs-battery.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/sbs-battery.c`
- Generic SBS smart-battery gas-gauge driver over SMBus/I2C, mapping a large set of SBS commands to `power_supply` properties, with optional GPIO-based presence detection, optional TI BQ20Zx5 manufacturer-access quirks, cached string properties, and delayed polling after external-power changes.
- Key machinery: `sbs_data[]` maps Linux properties to SBS registers/ranges; `sbs_get_property()` routes through raw-word, string-block, manufacture-date, chemistry parsing, and temporary battery-mode switching for charge-vs-energy units; presence handling also decides PEC enablement from `SPEC_INFO`.
- Integration/risk notes: DT/pdata knobs include retry counts, charger-broadcast suppression, and battery-detect GPIO; TI variants use manufacturer-access status/sleep commands. Visible risks include global static `sbs_serial[5]` shared across devices/readers, fallback string reads explicitly dropping PEC support, and fairly stateful presence detection that can flip based on property read failures when no GPIO is present.
