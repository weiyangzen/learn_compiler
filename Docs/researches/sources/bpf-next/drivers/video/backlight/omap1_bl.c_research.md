# Research: sources/bpf-next/drivers/video/backlight/omap1_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/omap1_bl.c`
OMAP1 backlight driver using SoC PWL registers for intensity and clock enable. Key symbols are `omapbl_send_intensity()`, `omapbl_send_enable()`, `omapbl_update_status()`, and probe-time mux configuration `omap_cfg_reg(PWL)` with a comment noting a UART3 conflict. Dependencies are OMAP1 IO/mux helpers, platform data `struct omap_backlight_config`, PM callbacks, and the backlight core. Study note: software separates “enabled” from “current_intensity,” so resume restores previous brightness only if the backlight was logically enabled.
