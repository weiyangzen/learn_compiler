# Research: sources/bpf-next/fs/nfs/flexfilelayout/flexfilelayout.h

Source group: `group-003610-e19837409175`
Grouped report: `Docs/researches/groups/group-003610-e19837409175_research.md`

## `sources/bpf-next/fs/nfs/flexfilelayout/flexfilelayout.h`
- Purpose: shared data definitions and inline helpers for the flexfiles layout driver and its device-handling companion.
- Important symbols:
  flags `FF_FLAGS_NO_LAYOUTCOMMIT`, `FF_FLAGS_NO_IO_THRU_MDS`, `FF_FLAGS_NO_READ_IO`.
  core structs: `nfs4_ff_layout_ds`, `nfs4_ff_layout_ds_err`, `nfs4_ff_layout_ds_stripe`, `nfs4_ff_layout_mirror`, `nfs4_ff_layout_segment`, `nfs4_flexfile_layout`, `nfs4_flexfile_layoutreturn_args`.
  inline accessors/macros like `FF_LAYOUT_FROM_HDR`, `FF_LAYOUT_LSEG`, `FF_LAYOUT_COMP`, `FF_LAYOUT_DEVID_NODE`, `FF_LAYOUT_MIRROR_COUNT`.
  stripe selector `nfs4_ff_layout_calc_dss_id`.
- Dependencies/configuration: depends on generic pNFS types from `../pnfs.h`, Linux creds/RCU/refcount, and NFS-specific objects like `nfs_fh`, `nfs4_stateid`, `nfs4_deviceid_node`, `nfs_file_localio`.
- Integration role: establishes the ABI between `flexfilelayout.c` and `flexfilelayoutdev.c`; most of the driver’s lifetime, error, and stats state hangs off these structs.
- Risks:
  many helpers assume `mirror_ds` and `ds_versions[0]` exist; callers need prior initialization checks.
  `NFS4_FLEXFILE_LAYOUT_MAX_*` constants are the main visible OOM/sanity guardrails.
- Study notes: map structure ownership carefully:
  layout header owns mirror list and error list;
  lseg owns mirror references;
  stripes own FH arrays and RCU creds;
  deviceid nodes are separately refcounted.
