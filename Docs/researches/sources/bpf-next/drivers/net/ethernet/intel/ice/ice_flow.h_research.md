# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_flow.h

Source group: `group-002499-38d8552a3183`
Grouped report: `Docs/researches/groups/group-002499-38d8552a3183_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_flow.h`
- Purpose: public flow-programming interface and shared flow/RSS model.
- Important symbols/config:
  hash-field macros (`ICE_FLOW_HASH_*`) build common RSS/profile field sets;
  `enum ice_flow_seg_hdr` and `enum ice_flow_field` define the protocol/header vocabulary;
  `struct ice_flow_seg_info`, `ice_flow_fld_info`, `ice_flow_prof`, `ice_flow_entry`, and `ice_rss_hash_cfg` are the main software-facing objects;
  `static_assert(ICE_FLOW_FIELD_IDX_MAX <= 64)` enforces the bitmask ABI used throughout the implementation.
- Dependencies: includes `libie/pctype.h`, `ice_flex_type.h`, and `ice_parser.h`.
- Integration role: this header is the contract between caller code and `ice_flow.c`; it lets callers describe match fields, raw fields, RSS hash settings, and parser-derived profiles without handling TCAM/XLT details directly.
- Risks: many semantics are encoded as bitmasks and offset conventions rather than stronger types; callers must set header bits and field layouts consistently or later validation/build steps fail.
- Study notes: the most important definitions are `ice_flow_seg_info` and the hash/header enums, because they drive both profile lookup and extraction-sequence generation.
