# Research: sources/bpf-next/fs/xfs/xfs_qm_bhv.c

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_qm_bhv.c`
- Purpose: quota behavior around mount-time policy decisions and project-quota-aware `statvfs`.
- Important symbols: `xfs_qm_statvfs`, `xfs_fill_statvfs_from_dquot`, `xfs_qm_validate_state_change`, `xfs_qm_newmount`, `xfs_qm_resume_quotaon`.
- Configuration/feature branches: metadir filesystems get quota-state restoration from on-disk flags; read-only or norecovery mounts reject quota state changes; project quota is used to virtualize directory-tree capacity reporting.
- Dependencies: relies on dquot lookup/locking, mount sb flags, quota macros, and generic VFS `kstatfs`.
- Integration role: small policy layer between mount option parsing / mount sequencing and the main quota engine; also adapts project quota semantics into filesystem stats visible to userspace.
- Risks: mount-time logic deliberately zeroes `m_qflags` and defers real initialization when quotacheck is needed; callers must preserve/restore saved flags correctly.
- Study notes: read `xfs_qm_newmount` as the handoff point between superblock quota state and later `xfs_qm_mount_quotas`.
