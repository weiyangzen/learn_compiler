# Research: sources/bpf-next/include/trace/events/mlxsw.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/mlxsw.h`
- Purpose: traces specific mlxsw Spectrum ACL TCAM/ATCAM rehash, migration, spill, and rollback-failure points.
- Important symbols: a small set of pointer-only events such as `mlxsw_sp_acl_atcam_entry_add_ctcam_spill` and `mlxsw_sp_acl_tcam_vregion_*`.
- Dependencies/integration: depends on internal driver structs for Spectrum ACL region objects. Risk/study note: events are deliberately minimal and intended for correlating control-flow transitions rather than exposing policy contents.
