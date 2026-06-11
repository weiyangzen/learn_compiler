# Research: sources/bpf-next/fs/nilfs2/ioctl.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/ioctl.c`
- Purpose/integration: user-kernel control surface for NILFS-specific management: checkpoint/snapshot control, stats/info queries, GC preparation/cleaning, resize, trim, allocation-range changes, file flags, and filesystem label changes.
- Key symbols/deps: generic marshaling helper `nilfs_ioctl_wrap_copy()`, command handlers like `nilfs_ioctl_change_cpmode()`, `..._get_cpstat()`, `..._clean_segments()`, `..._sync()`, `..._resize()`, `..._trim_fs()`, `..._set_fslabel()`, and the dispatchers `nilfs_ioctl()` / `nilfs_compat_ioctl()`. Depends on cpfile/sufile/dat/bmap/segment/gcinode services and mount write permissions/capability checks.
- Risks/study notes: `NILFS_IOCTL_CLEAN_SEGMENTS` is the densest path: it copies multiple user arrays, serializes GC with `THE_NILFS_GC_RUNNING`, stages source blocks into GC inodes, then delegates to cleaner logic. Many handlers perform explicit transaction begin/commit/abort and require `CAP_SYS_ADMIN`.
