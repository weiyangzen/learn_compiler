# Research: sources/bpf-next/drivers/thermal/spear_thermal.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/spear_thermal.c`
- Purpose/integration: Minimal ST SPEAr thermal driver that reads a 7-bit temperature field directly from one MMIO register, exposes a tripless thermal zone, and toggles sensor enable bits plus clock on suspend/resume.
- Key points/risks/study: Important symbols are `spear_thermal_dev`, DT property `st,thermal-flags`, `thermal_tripless_zone_device_register()`, and the simple `raw * 1000` conversion. Risks: no calibration/overflow/error handling, temperature validity is assumed after hardware-specific startup delay mentioned only in comments, and suspend/resume blindly rewrites enable flags.
