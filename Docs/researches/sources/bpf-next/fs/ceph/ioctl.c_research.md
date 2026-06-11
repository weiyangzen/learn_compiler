# Research: sources/bpf-next/fs/ceph/ioctl.c

Source group: `group-003554-2658e4007fdb`
Grouped report: `Docs/researches/groups/group-003554-2658e4007fdb_research.md`

## `sources/bpf-next/fs/ceph/ioctl.c`
- Purpose: dispatch and implement CephFS-specific ioctls plus fscrypt ioctl forwarding/vetting.
- Important symbols:
  - Layout ioctls: `ceph_ioctl_get_layout`, `ceph_ioctl_set_layout`, `ceph_ioctl_set_layout_policy`, `__validate_layout`.
  - Data placement query: `ceph_ioctl_get_dataloc`.
  - Per-file mode toggles: `ceph_ioctl_lazyio`, `ceph_ioctl_syncio`.
  - Fscrypt gating: `vet_mds_for_fscrypt`, `ceph_set_encryption_policy`.
  - Dispatcher: `ceph_ioctl`, with debug helper `ceph_ioctl_cmd_name`.
- Configuration and protocol-relevant behavior:
  - Layout validation enforces page alignment and membership in `mdsmap->m_data_pg_pools`.
  - Fscrypt support is accepted only if an MDS session advertises `CEPHFS_FEATURE_ALTERNATE_NAME`.
  - `ceph_set_encryption_policy` rejects directories with striped layout (`stripe_count > 1`).
- Dependencies:
  - Relies on Ceph MDS request APIs for layout changes, OSD mapping helpers for dataloc, fscrypt ioctl helpers, and usercopy helpers for ioctl payloads.
- Integration role:
  - Exposes cluster-specific functionality to userspace: file layout manipulation, physical object placement introspection, and Ceph-specific consistency mode toggles.
- Risks:
  - Ioctl ABI is stable surface area; structures in `ioctl.h` and exact command routing matter for userspace compatibility.
  - `vet_mds_for_fscrypt` stops after the first non-null session slot, so mixed-feature session sets may deserve scrutiny.
- Study notes:
  - The easiest path to understand is `GET_DATALOC`: it shows how Ceph maps logical file offsets to object/pool/PG/OSD data.
  - Layout setters are MDS operations, while dataloc is OSD-map derived and read-only.
