# Research: sources/bpf-next/include/linux/device_cgroup.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/device_cgroup.h`
- Purpose: inline permission helpers for device cgroup / BPF device access enforcement.
- Important symbols/config: access bits `DEVCG_ACC_*`, device-type bits `DEVCG_DEV_*`, core check `devcgroup_check_permission()`, and inode-oriented wrappers `devcgroup_inode_permission()` and `devcgroup_inode_mknod()`.
- Dependencies/integration: plugs VFS inode permission/mknod paths into cgroup device policy enforcement; enabled for either `CONFIG_CGROUP_DEVICE` or `CONFIG_CGROUP_BPF`.
- Risks/study notes: helpers intentionally bypass checks for non-device inodes and for `WHITEOUT_DEV` char-device whiteouts. Disabled-config stubs return success unconditionally, so callers must treat these as authorization hooks only, not general validation.
