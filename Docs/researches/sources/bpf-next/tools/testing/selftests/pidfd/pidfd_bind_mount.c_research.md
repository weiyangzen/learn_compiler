# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_bind_mount.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_bind_mount.c`
Purpose: validates pidfd exposure through mount APIs and reopening semantics. Important symbols: fixture state with pidfd stats/version, tests `bind_mount`, `reopen`, `bind_mount_reopen`, and calls to `sys_open_tree`, `move_mount`, `FS_IOC_GETVERSION`. Dependencies/integration: requires mount namespace isolation, pidfd open support, and wrapper helpers from `../filesystems/wrappers.h` for new mount syscalls. Risks/study notes: the test compares device/inode plus generation to prove reopened handles refer to the same pidfs object; cleanup must handle mounted temp paths correctly.
