# Research: sources/bpf-next/drivers/gpu/drm/rockchip/cdn-dp-core.h

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/cdn-dp-core.h`
- Purpose: shared declarations and state structures for the Cadence DP driver.
- Important symbols: `enum audio_format`, `struct audio_info`, `struct video_info`, `struct cdn_firmware_header`, `struct cdn_dp_port`, `struct cdn_dp_device`.
- Integration role: defines the in-memory contract used by both `cdn-dp-core.c` and `cdn-dp-reg.c`, especially firmware metadata, DP port state, audio/video config, and cached DPCD/link parameters.
- Dependencies: DRM bridge/panel/probe headers, DP helper definitions, HDMI codec types, Rockchip DRM private types.
- Risks: many fields are mutable across IRQ/workqueue/runtime-PM contexts (`connected`, `active`, `fw_loaded`, `max_rate`, `active_port`), so locking discipline in the C files matters more than the header itself shows.
- Study notes: `port[MAX_PHY]` plus `active_port` explains why the core supports multiple Type-C-facing PHY/extcon pairs under one logical DP block.
