# Research: sources/bpf-next/drivers/phy/renesas/phy-rcar-gen2.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/renesas/phy-rcar-gen2.c`
- Purpose: Renesas R-Car Gen2 USB PHY driver that multiplexes shared PHY channels between two consumers per channel and powers USBHS variants when selected.
- Important symbols/config: `struct rcar_gen2_channel` owns two `struct rcar_gen2_phy` objects and a `selected_phy` owner marker. Match data provides per-channel `select_value` tables and chooses between `rcar_gen2_phy_ops` and `rz_g1c_phy_ops`.
- Dependencies/integration: generic PHY, platform MMIO, one shared `usbhs` clock, device-tree child nodes for channels, and OF PHY xlate that maps a child-node phandle plus argument index to one of two PHY instances.
- Runtime behavior: `rcar_gen2_phy_init()` uses `cmpxchg()` on `selected_phy` to enforce one active consumer per channel, enables the clock, and updates `UGCTRL2` mux bits. `power_on()/power_off()` only do extra PLL/SUSPM sequencing when the selected path is USBHS rather than PCI/USB3.
- Risks/study notes: `clk_prepare_enable(drv->clk)` in `rcar_gen2_phy_init()` ignores its return value. The exclusive-access model is notable: two PHY handles exist per channel, but only one may be initialized at a time. Power sequencing differs between generic Gen2 and RZ/G1C match data, so the select table and ops pairing matters.
