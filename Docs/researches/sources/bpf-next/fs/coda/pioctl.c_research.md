# Research: sources/bpf-next/fs/coda/pioctl.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/coda/pioctl.c`
Purpose: exposes Coda-specific pioctl behavior through a special inode/file interface. Important symbols: `coda_ioctl_inode_operations`, `coda_ioctl_operations`, `coda_pioctl()`, and the permission rule that denies execute but otherwise allows access. It depends on path lookup (`user_path_at()`), shared-superblock identity checks, `PioctlData` from userspace, and `venus_pioctl()` for the actual upcall. Integration role: a control path from userspace into Venus for filesystem-specific management; risks/study notes are raw user-memory handling, same-superblock enforcement, and the assumption that looked-up target dentries are Coda-managed before forwarding the request.
