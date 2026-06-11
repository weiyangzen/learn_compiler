# Research: sources/bpf-next/include/drm/bridge/dw_mipi_dsi.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/bridge/dw_mipi_dsi.h`
- Purpose: public interface for Synopsys DW MIPI DSI host/bridge integration.
- Important symbols: `dw_mipi_dsi_plat_data` carries MMIO base, lane limits, mode validation/fixup hooks, input bus format negotiation, PHY ops, host attach/detach ops, and opaque `priv_data`. `dw_mipi_dsi_phy_ops` exposes lane-rate, timing, and escape-clock calculation hooks.
- Dependencies/integration: tightly tied to DRM bridge/atomic/connector/CRTC types and MIPI DSI device registration. Platform drivers probe the core and later bind it to an encoder; `dw_mipi_dsi_set_slave()` supports multi-host pairing.
- Risks: the interface splits responsibility across mode validation, PHY rate calculation, and input bus format selection, so mismatches between these callbacks can create accepted-but-unprogrammable modes. `base` is raw `void __iomem *`, so resource ownership/lifetime is external.
- Study notes: `get_input_bus_fmts()` is the main bridge-chain negotiation point; track it together with `mode_valid()` when studying format conversion behavior.
