# Research: sources/bpf-next/tools/testing/selftests/filesystems/nsfs/iterate_mntns.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/nsfs/iterate_mntns.c`
Purpose: tests nsfs ioctl-based mount-namespace iteration: retrieving namespace info, walking forward/backward through namespaces, and ensuring unrelated autofs ioctls are rejected.

Important symbols/configuration: `struct mnt_ns_info`, ioctl numbers `NS_MNT_GET_INFO`, `NS_MNT_GET_NEXT`, `NS_MNT_GET_PREV`, fixture storing 11 namespace fds/IDs, helper `mntns_in_list()`, and tests `iterate_all_forward`, `iterate_all_backwards`, `iterate_forward`, `iterate_backward`, `nfs_valid_ioctl`.

Dependencies/integration: requires repeated `unshare(CLONE_NEWNS)`, nsfs ioctls on `/proc/self/ns/mnt`, and kselftest harness. It validates ordering/traversal behavior in the namespace filesystem.

Risks/study notes: the tests assume enough namespace objects exist from the setup-created chain and that iteration order is stable relative to that chain. The final ioctl test confirms type-specific ioctl rejection with `ENOTTY`.
