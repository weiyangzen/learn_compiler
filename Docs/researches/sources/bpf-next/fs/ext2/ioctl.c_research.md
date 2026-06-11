# Research: sources/bpf-next/fs/ext2/ioctl.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/ioctl.c`
- Implements ext2-specific ioctls for inode generation and reservation-window size, plus generic file-attribute get/set plumbing.
- Important symbols: `ext2_ioctl()`, `ext2_compat_ioctl()`, `ext2_fileattr_get()`, `ext2_fileattr_set()`, `EXT2_IOC_GETVERSION`, `EXT2_IOC_SETVERSION`, `EXT2_IOC_GETRSVSZ`, `EXT2_IOC_SETRSVSZ`.
- Dependencies/integration: uses VFS ownership/write checks, mount write acquisition, inode dirtying, and reservation structures from `balloc.c`/`ext2_inode_info`.
- Risks/study notes: reservation-size ioctl is only meaningful for regular files on reservation-enabled mounts; fileattr setter masks user-modifiable bits but does not support `fsx` attributes; locking around `rsv_goal_size` is explicitly called out as a concern in comments.
