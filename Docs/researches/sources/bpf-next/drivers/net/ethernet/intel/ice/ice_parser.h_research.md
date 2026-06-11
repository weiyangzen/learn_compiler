# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser.h

Source group: `group-002502-f5e986020de4`
Grouped report: `Docs/researches/groups/group-002502-f5e986020de4_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser.h`
- Purpose: declares parser table formats, runtime state, result/profile structures, table sizes, and public parser APIs.
- Important symbols: core table structs (`ice_imem_item`, `ice_pg_cam_item`, `ice_bst_tcam_item`, `ice_xlt_kb`), runtime `struct ice_parser_rt`, outputs `struct ice_parser_result` and `struct ice_parser_profile`, and APIs such as `ice_parser_create`, `ice_parser_run`, `ice_parser_*_tunnel_set`.
- Dependencies/configuration: reflects hardware/package ABI through fixed entry sizes, table sizes, field widths, GPR indexes, and marker/flag capacities; depends on `ICE_FLOW_PTYPE_MAX` and `enum ice_block` from shared headers.
- Integration role: this header is the schema for the software parser emulator and profile builder; `ice_parser.c` fills these tables, and `ice_parser_rt.c` executes against them.
- Risks: many structs mirror packed hardware/package encodings conceptually but are stored as decoded software objects, so any mismatch between constants and package format breaks parsing globally; table sizes are compile-time fixed and assume package content respects those bounds.
- Study notes: GPR and marker constants are the key map for understanding runtime behavior; `flags_sw/acl/fd/rss` are distinct outputs, but only SW/FD/RSS are populated in the visible runtime code.
