# Research: sources/bpf-next/drivers/power/supply/samsung-sdi-battery.h

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/samsung-sdi-battery.h`
- Small config-gated interface header for the Samsung SDI battery database helper.
- If `CONFIG_BATTERY_SAMSUNG_SDI` is enabled it declares `samsung_sdi_battery_get_info()`, otherwise it provides a stub that always returns `-ENODEV`.
- Study note: this file is purely an integration shim for optional linking; consumers can call the helper unconditionally and handle absence via the stubbed return code.
