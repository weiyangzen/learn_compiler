# Research: sources/bpf-next/drivers/gpu/drm/bridge/display-connector.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/display-connector.c`
- Purpose: generic DT-described physical connector bridge for HDMI/DVI/DP/VGA/composite/S-Video.
- Important symbols/config: connector-type selection from OF compatible/properties; HPD GPIO/IRQ support; DDC adapter lookup; optional power regulator and `ddc-en` GPIO; passthrough bus-format negotiation via previous bridge queries.
- Dependencies/integration: DRM bridge detect/EDID/HPD ops, OF/I2C/regulator/GPIO/platform APIs, acts as terminal connector object in bridge chains.
- Risks/study notes: DP detection intentionally avoids DDC-only detect because DP needs DPCD, so behavior differs by connector type; supply is enabled at probe and held until remove, not per-enable.
