# Research: sources/bpf-next/drivers/thermal/st/st_thermal.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/st/st_thermal.c`
- Purpose/integration: Shared STi thermal core that allocates common regmap fields, powers sensors on/off, applies default calibration if bootloader did not, registers DT thermal zones/hwmon, and exposes common suspend/resume helpers.
- Key points/risks/study: Central abstractions are `st_thermal_sensor`, `st_thermal_compat_data`, and backend ops (`power_ctrl`, `regmap_init`, IRQ hooks); `st_thermal_register()` wires backend-specific data into the generic flow. Risks: exported unregister path mixes devm-managed zone registration with explicit unregister/removal helpers, and calibration fallback only checks whether `DCORRECT` is zero, not whether an existing value is sane.
