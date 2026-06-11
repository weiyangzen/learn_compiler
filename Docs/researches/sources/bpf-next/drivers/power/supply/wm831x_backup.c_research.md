# Research: sources/bpf-next/drivers/power/supply/wm831x_backup.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/wm831x_backup.c`
- Purpose/integration: WM831x backup-battery supply/charger driver; reads backup charger state and backup-battery voltage, and optionally programs charger behavior from `wm831x_pdata->backup`.
- Key points/risks: `wm831x_config_backup()` assembles register bits for enable/mode/voltage/current limits, unlocks protected registers, and writes `WM831X_BACKUP_CHARGER_CONTROL`; invalid platform values only log errors and continue. Presence is inferred from `WM831X_BKUP_CHG_STS`, which is really charging status, so “battery present” here is weaker than actual detection.
