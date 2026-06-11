# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser.c

Source group: `group-002502-f5e986020de4`
Grouped report: `Docs/researches/groups/group-002502-f5e986020de4_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser.c`
- Purpose: decodes packaged parser sections from `hw->seg` into in-memory tables, provides lookup/match helpers, and exposes parser/profile configuration APIs.
- Important symbols: generic builders `ice_parser_sect_item_get` and `ice_parser_create_table`; per-section parsers such as `ice_imem_parse_item`, `ice_metainit_parse_item`, `ice_pg_cam_parse_item`, `ice_bst_parse_item`; match helpers `ice_pg_cam_match`, `ice_bst_tcam_match`, `ice_ptype_mk_tcam_match`; top-level API `ice_parser_create`, `ice_parser_destroy`, `ice_parser_run`, `ice_parser_profile_init`.
- Dependencies/configuration: depends heavily on layout constants and structs from `ice_parser.h`, package enumeration helpers like `ice_pkg_enum_entry`/`ice_pkg_enum_section`, debug macros from `ice_osdep.h`, and runtime execution in `ice_parser_rt.c`.
- Integration role: converts DDP/package binary sections into software model tables used by the parser runtime and by profile generation for SW/ACL/FD/RSS blocks.
- Risks: extensive unaligned and typed pointer casts (`u64 *`, `u32 *`, `u16 *`) assume package data is suitably laid out; parsing correctness is tightly coupled to bitfield offsets and section sizes; `ice_ternary_match_byte` is subtle and worth validating carefully because matching semantics are easy to misread.
- Study notes: `no_offset` controls whether table indices come from section header offsets or are packed from zero; boost label parsing infers semantic label types by string prefixes; tunnel/DVM reconfiguration mutates parsed boost TCAM entries in place, so parser instances are stateful after creation.
