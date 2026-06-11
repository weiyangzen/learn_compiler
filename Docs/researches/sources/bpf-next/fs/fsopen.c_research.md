# Research: sources/bpf-next/fs/fsopen.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fsopen.c`
- **Purpose:** Implements fd-based mount API syscalls: `fsopen`, `fspick`, and `fsconfig`, plus the anonymous inode file backing for `struct fs_context`.
- **Important symbols:** `fscontext_read` exposes one log message per read; `fscontext_create_fd` wraps a context in an anon-inode fd; `fsopen` creates a mount context for a filesystem type; `fspick` creates a reconfigure context from a mounted root; `vfs_cmd_create` / `vfs_cmd_reconfigure` drive state transitions; `fsconfig` validates userspace arguments, materializes a `struct fs_parameter`, and dispatches to `vfs_fsconfig_locked`.
- **Dependencies/config:** Relies on `fs_context`, parser helpers, `anon_inode_getfd`, path lookup, `may_mount`, LSM hooks (`security_sb_kern_mount`), and mount-state helpers from `mount.h` / `internal.h`.
- **Integration role:** This is the userspace-facing front door for the modern mount API, feeding parsed parameters into filesystem `fs_context` operations and managing the create/reconfigure phase machine.
- **Risks:** Phase enforcement is strict and errors move contexts to failed states; user buffers are size-limited (`256` for keys/strings, `1 MiB` for binary values); values may be “stolen” by subsystems, so cleanup depends on callee-cleared pointers.
- **Study notes:** Track the phase enum changes carefully. The split between parameter-setting commands and terminal commands (`CREATE`, `RECONFIGURE`) is the main control-flow structure.
