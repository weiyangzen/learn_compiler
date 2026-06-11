# Research: sources/bpf-next/tools/testing/selftests/filesystems/fsmount_ns/fsmount_ns_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/fsmount_ns/fsmount_ns_test.c`
Purpose: tests `fsmount()` with `FSMOUNT_NAMESPACE`, including namespace creation, mount enumeration, `setns`, mount attributes, capability requirements, and behavior inside user namespaces.

Important symbols/configuration: helpers `get_mnt_ns_id*`, `dump_mounts()`, `create_tmpfs_fd()`, several fixtures (`fsmount_ns`, `fsmount_ns_caps`, `fsmount_ns_userns`, `fsmount_ns_mount_attrs`), and variant matrix covering `FSMOUNT_NAMESPACE` and `FSMOUNT_CLOEXEC`. It also validates mount attributes like `MOUNT_ATTR_RDONLY`, `NOEXEC`, `NOSUID`, `NOATIME`.

Dependencies/integration: nsfs ioctl `NS_GET_MNTNS_ID`, `listmount`, `statmount`, new mount API wrappers, `utils.h` helpers like `enter_userns`, `setup_userns`, `caps_down`, and kselftest harness. This is strong coverage of a new mount-namespace-producing `fsmount` mode.

Risks/study notes: many tests treat `EINVAL` as “feature not supported,” which is correct for forward-compat probing but can mask other invalid-argument cases if kernel ABI changes. `umount_fails_einval` vs `umount_succeeds` clearly distinguish namespaces entered from a detached namespace fd versus one created in a conventional mount namespace.
