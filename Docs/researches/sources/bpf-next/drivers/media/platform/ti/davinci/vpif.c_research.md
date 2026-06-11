# Research: sources/bpf-next/drivers/media/platform/ti/davinci/vpif.c

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif.c`
- Purpose: shared VPIF hardware/core driver. It exposes register base/lock globals, the table of supported SD/HD timing presets, mode-programming helpers, and a parent platform driver that optionally spawns child capture/display platform devices on DT systems.
- Important symbols: exported `vpif_base` and `vpif_lock`, timing table `vpif_ch_params`, hardware programming helpers (`vpif_set_mode_info`, `config_vpif_params`, `vpif_set_video_params`, `vpif_set_vbi_display_params`), and `vpif_probe`/`vpif_remove`.
- Dependencies: OF graph parsing, runtime PM, platform-device registration, register helpers from `vpif.h`, and timing constants from V4L2 DV timings.
- Integration role: centralizes low-level channel register programming reused by both capture and display drivers, and bridges modern DT parent-node probing to legacy child `vpif_capture`/`vpif_display` platform drivers.
- Risks: `vpif_probe()` returns early when no endpoint exists after enabling runtime PM and allocating `data`, so the intended lifecycle depends on the non-DT path outside this file; child devices share a static IRQ resource descriptor; the timing table must stay aligned with supported subdevice presets.
- Study notes: read `vpif_set_video_params()` first; both capture and display call it to program per-channel hardware once formats/standards are settled.
