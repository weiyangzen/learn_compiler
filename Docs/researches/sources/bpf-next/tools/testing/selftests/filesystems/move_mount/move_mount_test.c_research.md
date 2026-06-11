# Research: sources/bpf-next/tools/testing/selftests/filesystems/move_mount/move_mount_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/move_mount/move_mount_test.c`
Purpose: validates `MOVE_MOUNT_BENEATH`, especially on rootfs and on locked overmount stacks, including lock transfer (`MNT_LOCKED`) and containment invariants after mount-beneath operations.

Important symbols/configuration: fallback `MOVE_MOUNT_BENEATH`, helper `get_unique_mnt_id_fd()`, setup helpers `setup_locked_overmount()` and `create_detached_tmpfs()`, and tests covering rootfs success/failure cases, chroot interactions, locked transfer, and non-rootfs locked overmount behavior.

Dependencies/integration: new mount API wrappers (`sys_open_tree`, `sys_move_mount`, `sys_fsopen`, `sys_fsmount`), `setup_userns()`, `statmount`, `statx(STATX_MNT_ID_UNIQUE)`, and kselftest harness. It targets a subtle kernel mount-stack feature rather than generic move-mount use.

Risks/study notes: comments clearly encode the security model: lock transfer must preserve containment while allowing the displaced mount to be detached. This file is particularly useful for studying how user namespaces interact with mount locking and overmount stacks.
