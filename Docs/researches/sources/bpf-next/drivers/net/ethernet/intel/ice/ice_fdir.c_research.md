# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_fdir.c

Source group: `group-002498-ab528f1c5330`
Grouped report: `Docs/researches/groups/group-002498-ab528f1c5330_research.md`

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
