# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_clsf.c

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_clsf.c`
- Purpose: classifier/RFS acceleration support for ENIC, centered on IPv4 5-tuple filter programming and lifecycle management.
- Important symbols: `enic_addfltr_5t()` translates `flow_keys` into a hardware `struct filter`; `enic_delfltr()` removes filters; `enic_rfs_flw_tbl_init/free()` manage the software hash table; under `CONFIG_RFS_ACCEL`, `enic_rx_flow_steer()` installs/migrates per-flow steering and `enic_flow_may_expire()` periodically ages entries out.
- Dependencies: depends on hidden `vnic_dev_classifier()`/filter definitions, `flow_dissector`, RPS/RFS helpers, and the `enic_rfs_flw_tbl` embedded in `struct enic`.
- Integration role: ties kernel RFS requests to hardware steering, tracking filter IDs, desired RQ, and flow IDs in software.
- Risks/study notes: filter-space accounting via `rfs_h.free` is subtle and adjusted optimistically; update paths can briefly delete/readd hardware filters and may reorder traffic; `htbl_fltr_search()` is O(table size) across all buckets.
