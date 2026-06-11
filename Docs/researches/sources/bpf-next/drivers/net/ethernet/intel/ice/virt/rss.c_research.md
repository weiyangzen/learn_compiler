# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/rss.c

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/rss.c`
- Purpose: VF-side virtchnl RSS control for the `ice` SR-IOV path. It translates virtchnl RSS requests into ICE flow-hash/profile programming, updates VSI hash mode, and tracks/removes conflicting RSS contexts.
- Important symbols: `ice_vc_hdr_list` and `ice_vc_hash_field_list` are the core translation tables from `VIRTCHNL_PROTO_HDR_*` and field selectors to `ICE_FLOW_SEG_HDR_*` and `ICE_FLOW_FIELD_IDX_*`. `ice_vc_handle_rss_cfg()` is the main mailbox entrypoint. `ice_vc_parse_rss_cfg()` builds `struct ice_rss_hash_cfg`. `ice_add_rss_cfg_pre/post*()` and `ice_rem_rss_cfg_post()` maintain per-VF context for IP and GTP-U rule ordering/conflict handling.
- Dependencies: relies heavily on VF/PF state from `struct ice_vf`, `struct ice_vsi`, and HW helpers such as `ice_update_vsi`, `ice_add_rss_cfg`, `ice_rem_rss_cfg`, `ice_flow_set_parser_prof`, parser APIs, and virtchnl macros like `VIRTCHNL_TEST_PROTO_HDR_FIELD`.
- Integration role: sits behind `VIRTCHNL_OP_ADD_RSS_CFG`, `VIRTCHNL_OP_DEL_RSS_CFG`, RSS key/LUT/hash-function ops, and RSS hashcfg get/set ops. It bridges VF mailbox protocol to firmware/adminq/flow-programming state and caches per-VF RSS context in `vf->hash_ctx` and `vf->rss_prof_info`.
- Risks: `ice_vc_parse_rss_cfg()` mutates the incoming `proto_hdr` field selectors for fragment cases, so callers must not assume the request buffer remains pristine. `ice_add_rss_cfg_wrap()` can successfully program HW and then fail in post-processing, which risks SW/HW context drift. GTP-U ordering is table-driven and subtle; regressions here likely show up as wrong TCAM priority rather than immediate errors. Raw-profile code uses the first set ptype/profile mapping and assumes the parser/profile state matches that single identity.
- Study notes: read this as three layers: request validation (`ice_vc_validate_pattern`), translation (`ice_vc_parse_rss_cfg` / raw parser path), then conflict-aware install/remove wrappers. The IP/GTP-U context index helpers (`ice_calc_gtpu_ctx_idx`, `ice_map_ip_ctx_idx`) are the keys to understanding the rollback/moveout logic.
