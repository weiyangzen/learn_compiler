# Research: sources/bpf-next/drivers/net/phy/phy_port.c

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phy_port.c`
- Purpose: allocate, parse, and normalize `struct phy_port` objects describing physical/media-side ports of a PHY.
- Important symbols/config: `phy_port_alloc`, `phy_port_destroy`, `phy_of_parse_port`, `phy_port_update_supported`, `phy_port_restrict_mediums`, `phy_port_get_type`.
- Dependencies: firmware properties `media` and optional `pairs`; ethtool medium enums; `phy_caps_medium_get_supported`, `phy_caps_from_interface`, and `phy_caps_linkmodes`.
- Integration role: supports the newer multi-port/media-model used by `phy_device.c` for DT-defined MDI ports, SFP-facing MII ports, and aggregate supported-mode calculation.
- Risks: parser is strict about valid BaseT pair counts (`1/2/4`) and rejects `pairs` on non-BaseT media; support derivation changes depending on whether mediums were defined or only interface bitmaps are available.
- Study notes: `phy_port_update_supported()` is the key normalization step; it merges existing explicit `supported` bits with medium/pair restrictions instead of blindly overwriting them.
