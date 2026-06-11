# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-hydis-hv101hd1.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-hydis-hv101hd1.c`
- Purpose: minimal DRM MIPI-DSI driver for the Hydis HV101HD1 panel.
- Important symbols: `struct hv101hd1` with DSI pointer and two bulk supplies; `hv101hd1_prepare()` just enables regulators and issues `EXIT_SLEEP_MODE`/`SET_DISPLAY_ON`; `hv101hd1_disable()` performs the inverse DCS sequence.
- Configuration/data: one fixed 1366x768 mode, compatible `hydis,hv101hd1`, two supplies `vdd` and `vio`, 2 DSI lanes, RGB888, video + LPM mode.
- Dependencies: regulator bulk helpers, DRM panel core, DSI DCS helpers, DT backlight lookup.
- Integration role: straightforward fixed-mode panel binding with no reset GPIO and no vendor-specific init table.
- Risks: no error checking of `mipi_dsi_multi_context.accum_err` in prepare/disable, so DCS failures are effectively ignored. No orientation support.
- Study notes: this is the simplest pattern in the set: power rails plus generic DCS sleep/display commands only.
