# Research: sources/bpf-next/drivers/gpu/drm/bridge/cros-ec-anx7688.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cros-ec-anx7688.c`
- Purpose: minimal ChromeOS EC ANX7688 HDMI-to-DP bridge helper that filters modes using firmware-exposed DP bandwidth/lane count.
- Important symbols/config: identity checks via vendor/device/fw registers; `mode_fixup()` reads DP bandwidth/lane count and rejects modes exceeding available throughput; older firmware disables filtering.
- Dependencies/integration: simple I2C regmap-backed DRM bridge with only `mode_fixup`.
- Risks/study notes: bandwidth calculation assumes 8bpc RGB; no attach/EDID/detect logic here, so it is intended as a filtering stage in a larger bridge chain.
