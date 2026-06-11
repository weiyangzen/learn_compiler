# Research: sources/bpf-next/drivers/power/supply/samsung-sdi-battery.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/samsung-sdi-battery.c`
- This is not a hardware driver; it is a battery-database provider exporting `samsung_sdi_battery_get_info()` so other drivers can obtain a populated `power_supply_battery_info` by compatible string.
- Important content is the static characterization data: per-pack OCV-to-capacity tables, voltage-to-internal-resistance tables for charging/discharging, a generic temperature-resistance scaling table, and per-battery charge/voltage/temp limits inside `samsung_sdi_batteries[]`.
- Integration/risk notes: the helper logs detected model/capacity and returns `-ENODEV` for unknown compatibles. Visible caveats are already documented in-file: temperature compensation is a placeholder 100% table, some `voltage_min_design_uv` values are marked uncertain, and one pack has a `CHECKME` note on table selection.
