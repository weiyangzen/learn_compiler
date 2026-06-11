# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ethtool_fdir.c

Source group: `group-002498-ab528f1c5330`
Grouped report: `Docs/researches/groups/group-002498-ab528f1c5330_research.md`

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
