# Research: sources/bpf-next/drivers/video/backlight/locomolcd.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/locomolcd.c`
Sharp Collie/Zaurus LCD/frontlight support built on the Locomo companion chip, mixing exported LCD power control and a backlight device for frontlight intensity levels 0..4. Key symbols are global `locomolcd_dev`, `locomolcd_power()`, hard-coded frontlight mappings in `locomolcd_set_intensity()`, and PM gating through `LOCOMOLCD_SUSPENDED`. Dependencies are Locomo GPIO/register APIs, `locomo_frontlight_set()`, `sharpsl_param.comadj`, board detection via `machine_is_collie()`, and a `locomo_driver` rather than platform/SPI/I2C. Risks/study notes: single-device global state and local IRQ disabling reflect old board-specific assumptions, and intensity levels are discrete presets rather than linear brightness.
