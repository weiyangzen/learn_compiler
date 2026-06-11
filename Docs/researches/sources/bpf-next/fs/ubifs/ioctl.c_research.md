# Research: sources/bpf-next/fs/ubifs/ioctl.c

Source group: `group-003676-7843697aa273`
Grouped report: `Docs/researches/groups/group-003676-7843697aa273_research.md`

## `sources/bpf-next/fs/ubifs/ioctl.c`
- Purpose: handles UBIFS file attribute ioctls and fscrypt-related ioctl dispatch. Despite the file comment mentioning EXT2-compatible xattr ioctls, the visible code is mainly flag translation plus encryption ioctl plumbing.
- Important symbols/config: `UBIFS_SETTABLE_IOCTL_FLAGS` and `UBIFS_GETTABLE_IOCTL_FLAGS` define the ABI surface; `ubifs_set_inode_flags()` maps UBIFS inode flags to VFS `i_flags`; `ioctl2ubifs()` and `ubifs2ioctl()` provide the conversion layer.
- Core flow: `ubifs_fileattr_get()` exposes supported flags through `fileattr_fill_flags()`. `ubifs_fileattr_set()` validates requested flags, masks unsupported bits, strips `FS_DIRSYNC_FL` for non-directories, and delegates to `setflags()`, which budgets inode dirtiness, updates `ui->flags`, marks the inode dirty, and optionally forces synchronous writeback.
- Dependencies: VFS inode state, UBIFS budgeting (`ubifs_budget_space`, `ubifs_release_budget`), inode dirty/writeback paths, and fscrypt helper ioctls such as `fscrypt_ioctl_set_policy()` and key management calls.
- Integration role: this is the userspace control surface for persistent inode flags and encryption policy management. It bridges on-flash UBIFS flags with generic Linux filesystem ioctl/fileattr APIs.
- Risks/study notes: supported flag sets must stay consistent with the macros or ABI drift occurs. `setflags()`’s budgeting/release logic relies on existing dirty-state semantics (`release = ui->dirty`), so state transitions matter. Unsupported file types return `-ENOTTY`, and unknown flags return `-EOPNOTSUPP`.
