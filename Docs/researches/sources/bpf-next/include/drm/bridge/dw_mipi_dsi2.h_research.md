# Research: sources/bpf-next/include/drm/bridge/dw_mipi_dsi2.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/bridge/dw_mipi_dsi2.h`
- Purpose: public interface for the newer DW MIPI DSI2 block, similar to DSI1 but with explicit PHY interface typing and `regmap`-based register access.
- Important symbols: `enum dw_mipi_dsi2_phy_type` and `dw_mipi_dsi2_phy_iface` expose D-PHY vs C-PHY and PPI width, which is new relative to DSI1. `dw_mipi_dsi2_plat_data` parallels the DSI1 platform data layout.
- Dependencies/integration: uses DRM bridge atomic types, MIPI DSI device hooks, and `regmap` instead of a raw base pointer. Platform code probes, binds to an encoder, and unbinds/removes similarly to DSI1.
- Risks: PHY interface details are delegated to `get_interface()`, so downstream code must not assume D-PHY semantics. Capability/model negotiation spans both `mode_valid()` and PHY callback results.
- Study notes: this header is best read as a generational refinement of `dw_mipi_dsi.h`: same architectural seams, but stronger abstraction for PHY transport and register access.
