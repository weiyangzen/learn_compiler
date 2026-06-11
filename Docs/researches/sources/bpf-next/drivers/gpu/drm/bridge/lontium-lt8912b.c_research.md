# Research: sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt8912b.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt8912b.c`
- Purpose: MIPI DSI to HDMI/LVDS bridge driver for LT8912B. It sets up internal I2C sub-addresses, powers/configures the chip, bridges EDID/HPD detection, and exposes a connector when needed.
- Important symbols/config: dual regmap instances (`I2C_MAIN`, `I2C_CEC_DSI`) reflect chip sub-blocks; `struct lt8912` tracks the DSI host node, dummy I2C clients, regulators, reset GPIO, cached `videomode`, and downstream bridge.
- Core flow: probe parses DT, gets regulators and next bridge, creates dummy I2C devices for the chip’s secondary address space, registers the DRM bridge, then attaches to a remote MIPI DSI host. `mode_set()` caches timings, `enable()` programs video/DDS/LVDS sequences, and connector helpers fetch EDID from the next bridge.
- Dependencies/integration: DRM bridge plus explicit DRM connector, MIPI DSI host registration/attach, regmap, OF graph for DSI host and HDMI connector, bulk regulators.
- Risks: several configuration tables are hardcoded magic values; `lt8912_write_lvds_config()` comments say LVDS config is “not required for HDMI output” but it is always called in `lt8912_video_on()`. `lt8912_probe()` uses `static struct lt8912 *lt;`, which is suspicious for multi-instance safety.
- Study notes: the driver is really a bridge aggregator. It trusts the downstream HDMI connector bridge for EDID/HPD when available and falls back to its own cable-status register only otherwise.
