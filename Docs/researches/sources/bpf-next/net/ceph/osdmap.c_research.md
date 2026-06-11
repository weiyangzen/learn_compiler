# Research: sources/bpf-next/net/ceph/osdmap.c

Source group: `group-004045-e3b09b21bd0e`
Grouped report: `Docs/researches/groups/group-004045-e3b09b21bd0e_research.md`

## `sources/bpf-next/net/ceph/osdmap.c`
Purpose: decode full/incremental OSD maps, manage CRUSH topology/pool metadata, and compute object/PG to up/acting OSD mappings.

Important symbols/configuration: CRUSH decode helpers, `ceph_osdmap_alloc/destroy`, `ceph_osdmap_decode`, `osdmap_apply_incremental`, `decode_pool`, `decode_new_up_state_weight`, `ceph_pg_pool_by_id`, `__ceph_object_locator_to_pg`, `ceph_pg_to_up_acting_osds`, `ceph_pg_to_primary_shard`, `ceph_is_new_interval`, and CRUSH locality helpers. Workspace pooling (`workspace_manager`) amortizes CRUSH scratch allocation.

Dependencies: Ceph decode helpers, CRUSH hash/mapper, libceph string helpers, and rbtrees for pools/temp mappings/upmaps/CRUSH names. It feeds mapping decisions directly into `osd_client.c`.

Integration role: authoritative local view of cluster layout. `osd_client.c` uses it for pool existence/full checks, object->PG translation, acting/up sets, resend decisions, read-localization, and split detection.

Risks: decoding accepts many protocol versions and conditionally skips legacy/new fields, so compatibility bugs are easy; incremental application ordering matters (`new_weight`, then `new_state`, then `new_up_client`); upmap/temp/primary-affinity layers stack on top of CRUSH and can subtly change primary/replica selection.

Study notes: read in three passes: map decode/update pipeline, PG/pool/object mapping, then CRUSH locality/primary-affinity. `ceph_pg_to_up_acting_osds` is the key mapping endpoint used by the client.
