# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d27a1.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d27a1.c`
- Purpose: SPI/MIPI-DBI control driver for a Samsung S6D27A1 480x800 DPI RGB panel. It powers two rails, resets, exits sleep, unlocks “level 2” control, writes a long resolution/power/source/panel script, then turns display on.
- Important symbols/config: `s6d27a1_dbi_read_commands` exposes MTP ID reads; `s6d27a1_read_mtp_id()` logs three ID bytes; init is centered in `s6d27a1_power_on()` with named MCS commands like `RESCTL`, `MANPWR`, `PWRCTL1`, `SRCCTL`, and `PANELCTL`; mode setup also programs DPI bus flags and bus format.
- Dependencies/integration/risks: SPI-only control with `mipi_dbi_spi_init()`, DT backlight via `drm_panel_of_backlight()`, and no detach-time power-down beyond panel removal. The driver trusts a large opaque init sequence and uses ID reads only for logging, not validation, so mis-bound hardware could still be driven.
