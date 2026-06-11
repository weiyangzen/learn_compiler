# Research: sources/bpf-next/drivers/power/supply/twl4030_charger.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/twl4030_charger.c`
- Purpose/integration: substantial TWL4030/TPS65950 charger-control driver exposing both AC and USB supplies, integrating TWL I2C registers, OTG/USB PHY notifications, optional IIO VAC sensing, sysfs `mode`, backup-battery charging, and dynamic current-limit programming.
- Key points/risks: core logic is `twl4030_charger_update_current()`, which selects AC vs USB current path, toggles `CGAIN`, programs charge thresholds and current-reference registers, and coordinates delayed USB current ramping via `current_worker`. Risk areas are high: many magic register sequences/keys, several ignored write return values, dual charging modes (`AUTO`/`LINEAR`), and subtle semantics in `INPUT_CURRENT_LIMIT` reporting where AC/USB active-path inversion requires careful reading.
