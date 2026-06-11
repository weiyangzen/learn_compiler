# Research: sources/bpf-next/drivers/net/phy/phy_caps.c

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phy_caps.c`
- Purpose: canonical mapping layer between ethtool linkmode bitsets and phylib speed/duplex capability records.
- Important symbols/config: static `link_caps[__LINK_CAPA_MAX]`; init-time `phy_caps_init`; lookup helpers `phy_caps_lookup*`; converters `phy_caps_linkmode_max_speed`, `phy_caps_valid`, `phy_caps_linkmodes`, `phy_caps_from_interface`, `phy_caps_medium_get_supported`, `phy_caps_mediums_from_linkmodes`.
- Dependencies: `link_mode_params` from ethtool core, `linkmode_*` bitmap helpers, PHY interface enums.
- Integration role: used across phylib for advertisement clamping, autoneg result resolution, supported-speed enumeration, port medium filtering, and interface capability derivation.
- Risks: this table must track new ethtool speeds/linkmodes; `phy_caps_init()` intentionally fails boot-time init on unexpected speed metadata, so it is a maintenance choke point.
- Study notes: descending lookups mean “fastest common mode”; ascending reverse lookup means “slowest usable mode”, which explains its use in speed-down paths.
