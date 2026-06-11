# Research: sources/bpf-next/net/ceph/striper.c

Source group: `group-004045-e3b09b21bd0e`
Grouped report: `Docs/researches/groups/group-004045-e3b09b21bd0e_research.md`

## `sources/bpf-next/net/ceph/striper.c`
Purpose: file-layout striping math. Converts file byte ranges to object extents and back for striped Ceph layouts.

Important symbols/configuration: `ceph_calc_file_object_mapping`, `ceph_file_to_extents`, `ceph_iterate_extents`, `ceph_extent_to_file`, `ceph_get_num_objects`, plus internal extent lookup/merge helpers. Behavior depends on `stripe_unit`, `stripe_count`, and `object_size`.

Dependencies: Ceph layout/types and callers like `osd_client.c::calc_layout`.

Integration role: translates higher-level file offsets into object-number/object-offset ranges that OSD requests operate on.

Risks: callers must provide sorted file extents when accumulating into a shared `object_extents` list; list ordering/merge invariants are checked late with `WARN`; reverse mapping allocates variable numbers of file extents and assumes valid layout geometry.

Study notes: start with `ceph_calc_file_object_mapping`; the rest mostly builds batching/merging and reverse-mapping on top of that primitive.
