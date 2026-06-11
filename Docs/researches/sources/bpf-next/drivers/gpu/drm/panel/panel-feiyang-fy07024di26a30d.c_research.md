# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-feiyang-fy07024di26a30d.c

Source group: `group-001759-6a06f5016eec`
Grouped report: `Docs/researches/groups/group-001759-6a06f5016eec_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-feiyang-fy07024di26a30d.c`
- Purpose: simple DSI panel driver for a Feiyang 1024x600 panel with explicit datasheet timing comments around power and reset sequencing.
- Important symbols/config: two regulators (`dvdd`, `avdd`), optional reset GPIO, a very small init table (`0x80`..`0x86`), and one fixed preferred mode. `prepare()` documents timing windows `T1/T3/T5/T6/T12`; `unprepare()` documents `T11/T13`.
- Dependencies/integration: standard DRM panel + MIPI-DSI wiring, optional DT backlight, 4-lane RGB888 with `MIPI_DSI_MODE_VIDEO_BURST`, and standard DCS display on/off plus sleep entry on shutdown.
- Risks: `prepare()` enables `dvdd` then `avdd` but has no rollback if `avdd` enable fails; mode reporting does not populate physical size in `connector->display_info`; the init table is small enough that panel defaults outside these registers likely matter.
- Study notes: this file is mostly about board/panel sequencing discipline. The comments tie code delays to datasheet timing names, which makes it useful as a reference for regulator/reset ordering in other panel drivers.
