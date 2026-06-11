# Research: sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/overmount_chroot_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/overmount_chroot_test.c`
Purpose: tests behavior when a rootfs is replaced with tmpfs via `pivot_root`, a mountpoint is overmounted multiple times, and the process `chroot`s into the topmost layer.

Important symbols/configuration: `setup_root()` builds a private tmpfs-backed root and detaches the old root; `NR_OVERMOUNTS 5`; single test `overmount_chroot` records mount IDs per layer, writes layer markers, `chroot`s into `/newroot`, and verifies only the topmost marker remains visible.

Dependencies/integration: `enter_userns()`, mount namespace handling, `pivot_root`, `statmount`, and `count_mounts()` from `empty_mntns.h`. It complements empty-mount-namespace work by stressing overmount stack visibility after `chroot`.

Risks/study notes: cleanup is implicit via child exit rather than explicit unmount rollback. The test is useful for studying mount-layer hiding and mount-ID continuity across `chroot`.
