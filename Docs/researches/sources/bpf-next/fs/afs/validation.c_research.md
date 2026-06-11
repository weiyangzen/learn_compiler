# Research: sources/bpf-next/fs/afs/validation.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/validation.c`
- Purpose: vnode and volume coherency validation driven by callbacks, callback expiry, and VolSync timestamps.
- Important symbols/configuration: `afs_check_validity()`, `afs_validate()`, `afs_update_volume_state()`, `afs_update_volume_creation_time()`, `afs_update_volume_update_time()`, `afs_zap_data()`.
- Dependencies: volume callback counters (`cb_v_break`, `cb_v_check`, `cb_scrub`, `cb_ro_snapshot`), vnode callback state, `afs_fetch_status()`, volume status refresh, and pagecache invalidation/unmapping.
- Integration role: enforces cache coherency before filesystem operations by deciding when callback state is no longer trustworthy and forcing status revalidation.
- Risks: correctness depends on several counters mirroring each other across volume and vnode; RO replication and restore detection use timestamp regress/advance semantics and server exclusion checks; aggressive invalidation can happen on scrub or callback uncertainty.
- Study notes: this file explains the subsystem’s coherency model best; the top comment is effectively a design note and worth treating as authoritative for the visible code.
