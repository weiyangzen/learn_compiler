# Research: sources/bpf-next/drivers/thermal/dove_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/dove_thermal.c`
- Purpose: simple platform thermal driver for Marvell Dove, exposing one tripless thermal zone backed by MMIO sensor/control blocks.
- Key symbols: `dove_init_sensor()` programs averaging/calibration/reset/enable flow and busy-polls first reading; `dove_get_temp()` validates sensor state and converts raw register value with the documented linear formula.
- Dependencies/integration: platform resources are two MMIO regions; thermal registration uses `thermal_tripless_zone_device_register()` and `thermal_zone_device_enable()`.
- Risks/study notes: probe busy-waits up to 1,000,000 iterations; no explicit timeout delay between polls; no trip handling or interrupts; conversion constants are opaque vendor-derived values.
