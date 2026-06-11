# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_flow.c

Source group: `group-002499-38d8552a3183`
Grouped report: `Docs/researches/groups/group-002499-38d8552a3183_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_flow.c`
- Purpose: translates high-level flow/RSS descriptions into ICE hardware profiles: derives PTYPE sets, builds extraction sequences and masks, creates/removes flow profiles and entries, manages VSI associations, and programs RSS symmetry helpers.
- Important symbols/config:
  `ice_flds_info[]` is the canonical field catalog: header, bit offset, size, optional field mask.
  large `ice_ptypes_*` bitmaps encode which hardware PTYPEs match each logical header pattern.
  `ice_flow_proc_seg_hdrs`, `ice_flow_xtract_fld`, `ice_flow_create_xtrct_seq` build the extraction sequence and PTYPE bitmap.
  `ice_flow_add_prof_sync`/`ice_flow_rem_prof_sync` bridge to `ice_add_prof`/`ice_rem_prof` in the flex-pipe layer.
  RSS management centers on `ice_add_rss_cfg*`, `ice_rem_rss_cfg*`, `ice_rss_set_symm`, and AVF translation via `ice_add_avf_rss_cfg`.
- Dependencies: uses `ice_flex_pipe.h` APIs and `ice_flex_type.h` definitions, parser profile types from `ice_parser.h`, AVF RSS pctype constants, GRE header definitions, and general kernel bitmap/list/mutex helpers.
- Integration role: this is the driver’s higher-level flow DSL. It computes what to extract/hash/match; `ice_flex_pipe.c` then allocates/programs the actual hardware tables.
- Risks:
  static PTYPE bitmap tables are brittle and difficult to audit;
  sibling-field sharing and reversed-FV indexing must match hardware exactly;
  only FD and RSS blocks are supported in visible paths, with many unsupported combinations returning `-EOPNOTSUPP`;
  raw-field extraction and symmetry programming depend on careful bounds/offset assumptions.
- Study notes: follow the control flow from `ice_flow_add_prof()` to `ice_flow_proc_segs()` to `ice_add_prof()`. For RSS, separately trace `ice_add_rss_cfg_sync()` and the symmetric-hash helpers; RSS uses the same profile machinery but different lifecycle and matching rules.
