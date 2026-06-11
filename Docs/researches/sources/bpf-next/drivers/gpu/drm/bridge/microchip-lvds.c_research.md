# Research: sources/bpf-next/drivers/gpu/drm/bridge/microchip-lvds.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/microchip-lvds.c`
- Purpose: platform DRM bridge for Microchip SAM9X75 LVDS controller. It enables an on-chip LVDS serializer and chains to a panel bridge.
- Important symbols/config: direct MMIO register definitions for LVDSC control/config/status/write-protect; `struct mchp_lvds` holds MMIO base, `pclk`, and downstream panel bridge.
- Core flow: probe maps registers, gets `pclk`, discovers downstream panel/bridge from OF graph, enables runtime PM, and adds the bridge. `enable()` prepares the clock, resumes runtime PM, and runs `lvds_serialiser_on()` to clear write-protect, wait for config sync, program JEIDA/unbalanced/24-bit flags, and set serializer enable.
- Dependencies/integration: platform MMIO, runtime PM, clock framework, panel bridge discovery via `devm_drm_of_get_bridge()`.
- Risks: disable path does not explicitly turn serializer off; configuration is fixed to JEIDA 24-bit with no DT-driven variation; timeout in `lvds_serialiser_on()` only logs and returns void, so the caller cannot react.
- Study notes: unlike the many I2C bridge chips here, this is an SoC-integrated output block with very little dynamic negotiation.
