# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/serdes.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/serdes.c`
- **Purpose:** SERDES/PCS helpers for stats, register dumps, IRQ mapping, lane selection, and phylink state decoding.
- **Key symbols:** `mv88e6xxx_pcs_decode_state()` translates BMSR/LPA/vendor PHY status into `phylink_link_state`; `mv88e63xx*_serdes_get_lane()` maps logical ports plus cached CMODE into SERDES lane IDs; `*_get_stats()/get_regs()` expose debug/ethtool data.
- **Dependencies/integration:** Uses `chip->ports[port].cmode` from port configuration, MDIO accessors (`mv88e6xxx_phy_page_read`, `mv88e6xxx_phy_read_c45`), IRQ domains, and phylink/ethtool helpers.
- **Risks:** Lane mapping is entirely CMODE-dependent, so stale software CMODE will misaddress SERDES; some counters are accumulated in software (`mv88e6352_serdes_get_stats()`), while others are raw snapshots (`mv88e6390_serdes_get_stats()`), so semantics differ by family.
- **Study notes:** The lane-selection functions are the critical integration point with `port_set_cmode()`. Read those before the stats/dump helpers.
