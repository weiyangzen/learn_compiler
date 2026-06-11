# Research: sources/bpf-next/drivers/gpu/drm/rockchip/cdn-dp-core.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/cdn-dp-core.c`
- Purpose: high-level driver for the Cadence-based Rockchip DP block, including bridge/encoder setup, firmware loading, hotplug/extcon handling, PHY control, sink capability probing, link training orchestration, and DP audio bridge ops.
- Important symbols: `struct cdn_dp_device`, `cdn_dp_enable()/disable()`, `cdn_dp_bridge_atomic_enable()/disable()`, `cdn_dp_pd_event_work()`, `cdn_dp_request_firmware()`, `cdn_dp_audio_prepare()/shutdown()/mute_stream()`, `cdn_dp_bind()/unbind()/probe()`.
- Integration role: sits between DRM bridge/connector APIs and the lower-level mailbox/register transport in `cdn-dp-reg.c`; it is also the Rockchip component-facing entry for this output path.
- Dependencies: extcon for USB-C/DP lane ownership, PHY framework, syscon GRF, runtime PM, HDMI codec helpers for audio, EDID/DDC helpers, Rockchip encoder helpers, and firmware `rockchip/dptx.bin`.
- Notable behavior: connection state is driven asynchronously from `event_work`; the driver can bring the block up just to discover sinks, retrain on status loss, and notify userspace via `drm_bridge_hpd_notify()`.
- Risks: heavy concurrency surface around `dp->lock`, workqueue, runtime PM, and firmware request. Error handling is intricate; e.g. re-enable/retrain behavior depends on `connected`, `active`, sink count, and `active_port`. Firmware absence stalls functionality after repeated retries up to `CDN_FW_TIMEOUT_MS`.
- Study notes: read this file together with `cdn-dp-reg.c`; core.c owns policy/state machine, reg.c owns mailbox protocol and hardware programming.
