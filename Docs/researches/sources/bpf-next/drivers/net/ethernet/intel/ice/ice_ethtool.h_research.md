# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ethtool.h

Source group: `group-002498-ab528f1c5330`
Grouped report: `Docs/researches/groups/group-002498-ab528f1c5330_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ethtool.h`
- Purpose: small ethtool-facing header that defines data structures and PHY-to-ethtool translation tables shared by `ice_ethtool.c`.
- Important symbols/config:
  - `struct ice_phy_type_to_ethtool` maps AQ link-speed bits to ethtool link-mode bit numbers.
  - `struct ice_serdes_equalization_to_ethtool`, `struct ice_regdump_to_ethtool`, and `struct ice_port_topology` define the payload shape for extended register/serdes dumps.
  - `ICE_PHY_TYPE()` is the table-entry macro used by `phy_type_low_lkup[]` and `phy_type_high_lkup[]`.
- Dependencies visible here:
  - Assumes `ICE_AQ_LINK_SPEED_*`, `ETHTOOL_LINK_MODE_*_BIT`, and PHY type bit ordering from adminq/HW headers included elsewhere.
  - The lookup arrays are index-sensitive: array index must match the hardware PHY type bit number.
- Integration role:
  - `ice_phy_type_to_ethtool()` in the `.c` file uses these tables to build `supported` and `advertising` link-mode masks from hardware PHY bitfields.
  - Extended register dump code uses the topology/equalization structs as an ABI between internal queries and ethtool register payload formatting.
- Notable behavior/risk areas:
  - The mapping is effectively ABI-like inside the driver: wrong ordering or stale entries will silently advertise the wrong ethtool link modes.
  - Multiple PHY bits intentionally map to the same ethtool mode; correctness depends on preserving hardware bit semantics, not uniqueness.
- Study notes:
  - Treat `phy_type_low_lkup[]` and `phy_type_high_lkup[]` as canonical decode tables for this subsystem.
  - If link-mode bugs appear, this header is one of the first places to diff against hardware bit definitions.
