# Research: sources/bpf-next/init/do_mounts.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/init/do_mounts.h`
- Purpose: shared declarations/helpers for early mount and initrd code.
- Important symbols: prototypes for `mount_root_generic`, `mount_root`, `root_mountflags`, inline `create_dev`, config-gated `rd_load_image()` and `initrd_load()`, plus `init_flush_fput()`.
- Dependencies/integration: wraps init-specific syscall helpers and block/root device headers.
- Risks: `create_dev()` unlinks first, then recreates the node; callers rely on initramfs/rootfs context where these init syscalls are available.
- Study notes: tiny header, but it centralizes the config stubs used by the mount/initrd sources.
