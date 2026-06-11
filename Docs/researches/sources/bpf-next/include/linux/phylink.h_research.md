# Research: sources/bpf-next/include/linux/phylink.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phylink.h`
- Purpose: phylink core API that mediates MAC, PCS, and PHY negotiation/configuration for complex Ethernet links.
- Important symbols/config: negotiation/pause/mode constants (`MLO_*`, `PHYLINK_PCS_NEG_*`, `MAC_*`); `struct phylink_link_state`, `struct phylink_config`, `struct phylink_mac_ops`, `struct phylink_pcs`, `struct phylink_pcs_ops`; lifecycle APIs like `phylink_create()`, `phylink_connect_phy()`, `phylink_start()/stop()`, ethtool/WoL/EEE helpers.
- Dependencies/integration: sits on top of PHYLIB and optional PCS drivers, consuming `phy_interface_t`, linkmode masks, SFP/fwnode data, and MAC callbacks. It is the central integration point for modern Ethernet MAC drivers.
- Risks: callback contracts are nuanced; many comments explicitly limit which `phylink_link_state` fields are valid in each callback. Incorrect separation of MAC vs PCS responsibilities, or confusing `MLO_AN_*` with `PHYLINK_PCS_NEG_*`, is a common integration hazard.
- Study notes: the long kernel-doc blocks are the real value here. Read phylink as a state-machine contract: select interface/mode, validate, configure MAC/PCS, then resolve runtime link state and pause/EEE/WoL behavior.
