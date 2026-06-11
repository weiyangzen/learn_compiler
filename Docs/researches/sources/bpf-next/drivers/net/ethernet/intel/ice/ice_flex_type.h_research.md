# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_flex_type.h

Source group: `group-002499-38d8552a3183`
Grouped report: `Docs/researches/groups/group-002499-38d8552a3183_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_flex_type.h`
- Purpose: type/schema header for flex-pipe state and ABI-relevant layout.
- Important symbols/config:
  packet-type constants (`ICE_PTYPE_*`) and GTP/PTYPE-attribute definitions;
  tunnel/DVM table models (`ice_tunnel_table`, `ice_dvm_table`);
  per-block table structs (`ice_xlt1`, `ice_xlt2`, `ice_prof_tcam`, `ice_prof_redir`, `ice_es`, `ice_blk_info`);
  VSIG/PTG/profile state (`ice_prof_map`, `ice_vsig_prof`, `ice_tcam_inf`);
  packed on-wire/package structs such as `ice_prof_id_key`, `ice_prof_tcam_entry`, `ice_prof_id_section`, `ice_pkg_es`.
- Dependencies: includes `ice_ddp.h`; relies on Linux list/mutex primitives and endian-marked integer types.
- Integration role: shared data model for `ice_flex_pipe.c` and `ice_flow.c`; it defines both software bookkeeping and hardware/package record formats.
- Risks:
  many structs are layout-sensitive (`__packed`, bitfield masks, VSIG PF/index encoding), so small changes can break firmware/package interoperability;
  fixed maxima (`ICE_MAX_TCAM_PER_PROFILE`, `ICE_MAX_PTG_ATTRS`, `ICE_TUNNEL_MAX_ENTRIES`) bound behavior and can silently constrain new features.
- Study notes: treat this as the schema reference. The most important mental model is the block-local composition in `struct ice_blk_info`, because almost every algorithm in `ice_flex_pipe.c` navigates through those nested tables.
