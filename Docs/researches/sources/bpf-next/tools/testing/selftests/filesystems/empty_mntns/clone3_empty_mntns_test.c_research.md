# Research: sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/clone3_empty_mntns_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/clone3_empty_mntns_test.c`
Purpose: exhaustive validation of `clone3()` support for `CLONE_EMPTY_MNTNS`, including flag interactions, capability requirements, resulting mount topology, setns behavior, and overmounting a `nullfs` root with `tmpfs`.

Important symbols/configuration: `clone3_empty_mntns()`, `clone3_empty_mntns_supported()`, macro-generated `TEST_CLONE3_FLAGS`, and many focused tests such as `with_clone_fs_fails`, `with_pidfd`, `mount_properties`, `child_overmount_tmpfs`, `repeated`, and `setns_into_child_mntns`. It treats `CLONE_EMPTY_MNTNS` as implying `CLONE_NEWNS` and expects one mount initially.

Dependencies/integration: clone3 selftest headers, `empty_mntns.h`, `utils.h`, `wrappers.h`, new mount API syscalls, `statmount`/`listmount`, and kselftest harness. This file is a kernel ABI contract test for a new namespace creation path distinct from `unshare()`.

Risks/study notes: many checks are encoded as child exit codes, so failures are precise but terse. The `child_overmount_tmpfs` path is especially important: it documents why path lookup on `"/"` does not automatically follow the overmount and why a mount fd plus `fchdir`/`chroot` is necessary.
