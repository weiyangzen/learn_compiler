# Research: sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9611.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9611.c`
- Purpose: LT9611 DSI-to-HDMI bridge driver with EDID, HPD IRQs, HDMI infoframe hooks, and HDMI audio support.
- Important symbols/config: paged regmap; `struct lt9611` tracks up to two DSI inputs, bridge status, AC-mode DT flag, power/sleep state, cached EDID buffer, and HDMI audio metadata exposed via `drm_bridge`.
- Core flow: probe parses DT for one or two DSI sources and downstream bridge, initializes GPIOs/regulators, powers/resets chip, reads revision, requests IRQ, advertises HDMI-related bridge ops, adds bridge, then attaches one or two DSI devices. Atomic enable programs MIPI input, PLL, video timing, PCR, powers on the block, programs HDMI digital/PHY state, updates infoframes, and enables output.
- Dependencies/integration: DRM HDMI bridge helper callbacks are implemented directly (`hdmi_write_*_infoframe`, audio startup/prepare/shutdown, TMDS-rate validation); bridge uses next downstream object for detect/EDID/HPD semantics. Audio is integrated through `drm_bridge` HDMI-audio fields rather than a separate codec device.
- Risks: EDID logic only supports the base block plus one extension; several register-write-heavy helper paths ignore return values; `bridge_edid_read()` powers the device on but never powers it back off; IRQ handler emits KMS hotplug directly.
- Study notes: this file is a good example of newer DRM bridge HDMI integration. The HDMI infoframe methods map straight to device registers and let generic HDMI state helpers generate payloads.
