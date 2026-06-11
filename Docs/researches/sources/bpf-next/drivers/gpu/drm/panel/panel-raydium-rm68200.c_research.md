# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm68200.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm68200.c`
- Purpose: RM68200 MIPI-DSI panel driver using explicit manufacturer command pages (`CMD1`/`CMD2 P0..P3`) for power, GOA timing, and gamma setup.
- Important symbols/config: `dcs_write_seq()` and `dcs_write_cmd_seq()` abstract raw DCS buffer writes; the latter exists because some command blocks do not auto-increment addresses. Constants separate command pages and page-specific register meanings.
- Dependencies/integration: Uses a single `power` regulator, optional reset GPIO, DT backlight, and a fixed 2-lane RGB888 video-burst/LPM DSI configuration.
- Risks: Init is write-only and does not track per-command failures beyond ratelimited logging from low-level helpers; the file assumes the panel tolerates that. GOA timing programming is dense and datasheet-light, so maintenance cost is high.
- Study notes: `prepare()` powers, resets, runs `rm68200_init_sequence()`, then exits sleep and sets display on. `unprepare()` performs proper display-off/sleep entry before reset and power removal, unlike some simpler drivers.
