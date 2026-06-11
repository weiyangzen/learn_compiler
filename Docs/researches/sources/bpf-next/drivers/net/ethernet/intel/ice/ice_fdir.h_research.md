# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fdir.h

Source group: `group-002498-ab528f1c5330`
Grouped report: `Docs/researches/groups/group-002498-ab528f1c5330_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ethtool.c`
- Purpose: main `ethtool_ops` implementation for the Intel `ice` driver. It exposes stats, register dumps, self-tests, link/FEC/pause settings, RSS, ring/channel sizing, WoL, timestamping, module EEPROM access, and reset hooks for PF netdevs, safe mode netdevs, and representor netdevs.
- Important symbols/config:
  - Stats plumbing uses `struct ice_stats`, `ice_gstrings_vsi_stats`, `ice_gstrings_pf_stats`, `ICE_PFC_STATS_LEN`, `ICE_ALL_STATS_LEN()`, plus queue-derived stats from `alloc_txq/alloc_rxq`.
  - Link mode translation is driven by `phy_type_low_lkup[]` / `phy_type_high_lkup[]` from the header and the forced-speed tables `ice_adv_lnk_speed_*` + `ice_adv_lnk_speed_maps`.
  - Public entry tables are `ice_ethtool_ops`, `ice_ethtool_safe_mode_ops`, and `ice_ethtool_repr_ops`.
  - Flow Director and RSS entry points are delegated to helpers such as `ice_add_fdir_ethtool`, `ice_del_fdir_ethtool`, `ice_add_rss_cfg`, `ice_get_rss_cfg`.
- Dependencies visible here:
  - Core driver types/state from `ice.h`, `ice_lib.h`, `ice_dcb_lib.h`, `ice_flow.h`, `ice_fltr.h`, `ice_ethtool.h`.
  - AQ/firmware interactions for PHY, NVM, LLDP/DCBX, FEC, module EEPROM, loopback, serdes equalization, and FEC counters.
  - RX page access depends on `libeth` (`struct libeth_fqe`, `__netmem_to_page`).
- Integration role:
  - This file is the boundary between kernel ethtool APIs and the internal `ice` PF/VSI/queue model.
  - It enforces capability scoping heavily: many operations are PF-VSI-only, some are disabled in safe mode, and representors expose only a small stats/reset subset.
  - Reconfiguration paths (`set_link_ksettings`, `set_ringparam`, `set_channels`, `set_priv_flags`) translate user requests into AQ config or VSI teardown/rebuild flows.
- Notable behavior/risk areas:
  - Several operations serialize with `ICE_CFG_BUSY` and/or inspect device state bits; missed cleanup would block later config changes.
  - Link-setting logic has strict vs lenient media behavior, override PHY handling, and multiple fallbacks; this is easy to regress because supported vs advertised masks are computed from different sources.
  - Port-topology and module handling use hard-coded cage IDs and lane mappings; hardware SKU differences are a likely fragility point.
  - Loopback test manually allocates/configures rings and a temporary VSI, toggles MAC loopback, and depends on fixed byte signatures in test frames.
  - `ice_get_rxfh_fields()` reuses `ice_parse_hdrs(nfc)` based on caller-supplied `flow_type`; if the caller leaves that unset or inconsistent, output is effectively empty rather than diagnosed hard.
- Study notes:
  - Read this file in clusters: stats/strings, self-tests, PHY/FEC/link settings, RSS/Flow Director, queue sizing, coalesce, module/FEC stats, reset/ops tables.
  - Track PF-only guards (`vsi->type != ICE_VSI_PF`) and safe-mode branches; many codepaths are identical except for those gates.
  - The most integration-heavy functions are `ice_set_link_ksettings()`, `ice_set_ringparam()`, `ice_set_channels()`, and `ice_set_priv_flags()`.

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

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ethtool_fdir.c`
- Purpose: ethtool-facing Flow Director control plane. It translates ethtool RX classifier requests into internal `ice_fdir_fltr` objects and hardware flow-profile programming.
- Important symbols/config:
  - Flow-type conversion helpers: `ice_fltr_to_ethtool_flow()` and `ice_ethtool_flow_to_fltr()`.
  - Rule query APIs: `ice_get_ethtool_fdir_entry()` and `ice_get_fdir_fltr_ids()`.
  - Hardware profile lifecycle: `ice_fdir_set_hw_fltr_rule()`, `ice_fdir_rem_flow()`, `ice_fdir_release_flows()`, `ice_fdir_replay_flows()`.
  - Extraction/input-set builders: `ice_set_fdir_ip4_seg()`, `ice_set_fdir_ip6_seg()`, `ice_set_ether_flow_seg()`, `ice_cfg_fdir_xtrct_seq()`.
  - User flex extraction is parsed by `ice_parse_rx_flow_user_data()` with a 32-bit packed format and max offset `0x1fe`.
- Dependencies visible here:
  - Uses `ice_flow_*` profile APIs to define extraction sequences and attach them to VSIs.
  - Uses `ice_fdir_*` core helpers from `ice_fdir.c` for list management, descriptor/packet generation, counters, and programming.
  - ADQ/channel awareness is visible through `tc_map_vsi`, `ch_list`, and queue-to-channel remapping.
- Integration role:
  - This is the glue between ethtool ntuple/classifier semantics and the hardware’s stricter “one input set per flow type” model.
  - It maintains both software rule inventory (`hw->fdir_list_head`) and hardware profile state (`hw->fdir_prof[...]`), including replay after reset.
  - It also keeps per-queue sideband filter counters in channelized RX rings via `ice_update_per_q_fltr()`.
- Notable behavior/risk areas:
  - Mask support is intentionally narrow: many fields accept only all-zero or all-ones masks; partial masks usually return `-EOPNOTSUPP`.
  - Adding one rule can program both non-tunnel and tunnel variants if a tunnel port is open; resource accounting reflects that with `fltrs_needed`.
  - Profile mutation is global per flow type: if a flow type already has active filters or aRFS dependencies, changing its input set is rejected.
  - `ice_fdir_update_list_entry()` removes old HW state before inserting replacement state; rollback is partial and depends on later write success handling.
- Study notes:
  - Separate “profile programming” from “filter instance programming”: profiles define extractors, filter instances define concrete matches/destination queues.
  - The default perfect-rule bootstrap in `ice_fdir_create_dflt_rules()` matters because later logic may revert to those defaults when custom profiles are removed.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fdir.c`
- Purpose: low-level Flow Director support: packet templates, descriptor construction, resource allocation wrappers, generated training packets, and in-memory filter list utilities.
- Important symbols/config:
  - Large static packet-template table `ice_fdir_pkt[]` keyed by `enum ice_fltr_ptype`, with separate normal and tunnel packets.
  - Descriptor builders: `ice_set_dflt_val_fd_desc()`, `ice_set_fd_desc_val()`, `ice_fdir_get_prgm_desc()`.
  - Training-packet generator: `ice_fdir_get_gen_prgm_pkt()`, plus byte/field insertion helpers like `ice_pkt_insert_u16()`, `ice_pkt_insert_ipv6_addr()`, `ice_pkt_insert_u8_tc()`.
  - Resource/count helpers: `ice_alloc_fd_res_cntr()`, `ice_alloc_fd_guar_item()`, `ice_alloc_fd_shrd_item()`, `ice_get_fdir_cnt_all()`.
  - Software rule list helpers: `ice_fdir_find_fltr_by_idx()`, `ice_fdir_list_add_fltr()`, `ice_fdir_update_cntrs()`, `ice_fdir_is_dup_fltr()`.
- Dependencies visible here:
  - Relies on many hardware field macros, descriptor layouts, and resource-allocation AQ helpers from `ice_common.h`.
  - Consumed directly by `ice_ethtool_fdir.c` for classifier programming.
- Integration role:
  - Encodes the exact binary contract used to teach the hardware what packet shape corresponds to each Flow Director profile.
  - Converts higher-level `ice_fdir_fltr` fields into both the descriptor metadata and the byte-exact packet payload the hardware parser expects.
  - Maintains ordered software state for active filters and per-flow counters.
- Notable behavior/risk areas:
  - All packet offsets are hard-coded macros from `ice_fdir.h`; template layout and insertion offsets must stay perfectly aligned.
  - `ice_fdir_get_gen_prgm_pkt()` reverses source/destination fields because hardware interprets training packets from TX perspective; this is subtle and easy to mishandle elsewhere.
  - Duplicate detection in `ice_fdir_comp_rules()` compares only selected match fields per flow type; it does not visibly include all extension/flex/VLAN/destination metadata, so “duplicate” semantics are narrower than full rule identity.
  - Fragment handling is special-cased to `ICE_FLTR_PTYPE_NONF_IPV4_OTHER` via `ice_fdir_has_frag()`.
- Study notes:
  - Read this file as “serialization logic” for Flow Director.
  - The most important mental model is: `ice_ethtool_fdir.c` decides what to match, this file decides exactly how that match is encoded for hardware consumption.
