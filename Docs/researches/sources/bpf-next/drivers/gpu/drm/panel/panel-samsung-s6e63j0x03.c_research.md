# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63j0x03.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63j0x03.c`
- Purpose: small AMOLED DSI driver for a 320x320 panel, with vendor gamma tables mapped onto a raw backlight device. It powers rails, initializes panel state, then separately enables display and brightness-related control.
- Important symbols/config: `gamma_tbl[NUM_GAMMA_STEPS][GAMMA_CMD_CNT]`, `s6e63j0x03_get_brightness_index()`, and `s6e63j0x03_update_gamma()` define brightness behavior; `panel_init()` unlocks level 2 and MTP access, sets porch/frame timing, CASET/PASET with `FIRST_COLUMN`, LTPS timing, TE edge, and exits sleep; probe uses 1-lane RGB888 DSI with reduced horizontal blanking flags.
- Dependencies/integration/risks: custom backlight is separate from standard DCS brightness and only updates the gamma/MTP command set. The fixed `FIRST_COLUMN` offset is panel-specific and easy to miss when studying display addressing. Error handling is straightforward but not defensive against partial init progress after some DCS writes.
