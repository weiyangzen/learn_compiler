# Research: sources/bpf-next/fs/fcntl.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fcntl.c`
- Purpose: generic VFS `fcntl` implementation, not FAT-specific, but relevant because FAT file and directory ops plug into generic lease, async, and flag-setting infrastructure.
- Important symbols: `setfl()` applies mutable open flags; `do_fcntl()` dispatches the main command set; `f_setown`/`f_getown` and related helpers manage SIGIO ownership; `fasync_*` manages async notification lists; syscall frontends are `SYSCALL_DEFINE3(fcntl)` and compat variants.
- Dependencies: uses generic VFS/filelock/security/pipe/memfd/poll infrastructure. FAT integration points visible in this subset are indirect: FAT file ops provide `.setlease`, `.unlocked_ioctl`, `.compat_ioctl`, and regular file descriptors can still flow through this code.
- Integration role: acts as the VFS-side command engine that FAT inherits for commands not handled by FAT-specific ioctls. FAT’s `fat_generic_ioctl()` is invoked through file ops, while `fcntl.c` covers orthogonal descriptor semantics like `F_SETFL`, `F_SETOWN`, and leases.
- Risks: broad syscall surface with many compat/user-copy paths; semantics depend on file mode bits like `FMODE_PATH`, `FMODE_CAN_ODIRECT`, and installed file ops. For FAT study, the main risk is assuming these behaviors live in FAT when they are generic.
- Study notes: only use this file to understand how FAT-exposed file descriptors interact with generic `fcntl` machinery. The FAT-specific behavior itself is in `file.c`, not here.
