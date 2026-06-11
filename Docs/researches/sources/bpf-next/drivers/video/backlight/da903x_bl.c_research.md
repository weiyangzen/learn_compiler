# Research: sources/bpf-next/drivers/video/backlight/da903x_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/da903x_bl.c`
Backlight driver for Dialog DA9030/DA9034 PMIC WLED outputs, exposing one backlight per PMIC child platform device. Core logic lives in `da903x_backlight_set()`, which selects per-chip register programming and toggles DA9034 boost enable only on 0/nonzero transitions. Dependencies are the DA903x MFD register helpers (`da903x_write/update/set_bits/clr_bits`), platform IDs (`DA9030_ID_WLED`, `DA9034_ID_WLED`), and optional `da9034_backlight_pdata` for output-current setup. Risk/study note: probe writes DA9034 current settings whenever `pdata` exists, even though the device ID branch later may select DA9030 behavior.
