# Research: sources/bpf-next/drivers/power/supply/twl4030_madc_battery.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/twl4030_madc_battery.c`
- Purpose/integration: simple battery gauge using TWL4030 MADC/IIO channels (`temp`, `ichg`, `vbat`) plus platform calibration tables to estimate capacity, charge, temp, and time-to-empty; exports `twl4030_battery`.
- Key points/risks: `twl4030_madc_bat_voltscale()` chooses charging vs discharging calibration arrays and linearly interpolates capacity; probe sorts both calibration arrays before use. There is no visible validation of `pdata` or calibration sentinel layout before sorting/indexing, so malformed platform data can break interpolation.
