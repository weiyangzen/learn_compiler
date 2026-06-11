# Research: sources/bpf-next/fs/gfs2/sys.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/sys.c`
- Purpose: sysfs control/inspection surface for a mounted GFS2 instance, including generic FS attributes, lock-module controls, tuneables, and uevents.
- Important symbols/config: `struct gfs2_attr`, attribute groups for root attrs (`id`, `status`, `fsname`, `uuid`, `freeze`, `withdraw`, `statfs_sync`, `quota_sync`, `quota_refresh_*`, `demote_rq`), `lock_module` attrs (`proto_name`, `block`, `jid`, `first`, `recover`, etc.), tune attrs (`quota_quantum`, `statfs_slow`, `withdraw_helper_timeout`, etc.), plus `gfs2_sys_fs_add()/del()` and `gfs2_sys_init()/uninit()`.
- Dependencies/integration/risk/study notes: drives helpers in `super.c`, `util.c`, quota, recovery, and glock code; writes are mostly `CAP_SYS_ADMIN` gated but can force freeze/thaw, withdraw, demotion, and recovery, so userspace tooling effectively participates in cluster-state transitions; study with the sysfs group layout and the `KOBJ_ADD`/`KOBJ_OFFLINE` uevent flows.
