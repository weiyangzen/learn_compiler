# Research: sources/bpf-next/drivers/net/ethernet/xilinx/Kconfig

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/Kconfig`
Purpose: Kconfig menu for Xilinx Ethernet drivers.

Important symbols/configuration:
- Vendor gate `NET_VENDOR_XILINX`.
- Drivers: `XILINX_EMACLITE`, `XILINX_AXI_EMAC`, `XILINX_LL_TEMAC`.
- `XILINX_AXI_EMAC` selects `PHYLINK` and `DIMLIB`; `LL_TEMAC` selects `PHYLIB`.

Dependencies:
- Mostly `HAS_IOMEM`; AXI Ethernet additionally depends on `XILINX_DMA`.

Integration role:
- Encodes which networking core each driver builds against: phylib for TEMAC, phylink for AXI Ethernet.

Risks:
- Feature selection differs materially by driver family; shared user expectations across Xilinx NICs would be wrong.

Study notes:
- This subset includes full LL TEMAC code and only the AXI Ethernet header, so the `PHYLINK` selection aligns with visible header design.
