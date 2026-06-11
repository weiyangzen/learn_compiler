# Research: sources/bpf-next/tools/testing/selftests/mount_setattr/mount_setattr_test.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mount_setattr/mount_setattr_test.c`
- Purpose: comprehensive selftest harness for `mount_setattr()`, `open_tree()`, detached mount trees, mount propagation, idmapped mounts, `MOUNT_ATTR_NOSYMFOLLOW`, and related namespace restrictions.
- Important symbols/config: raw syscall shims `sys_mount_setattr()` and `sys_open_tree_attr()`; namespace helpers `create_and_enter_userns()`/`prepare_unpriv_mountns()`; fixtures `mount_setattr` and `mount_setattr_idmapped`; many `TEST_F` cases validate attribute semantics, recursive behavior, open-tree attach/move rules, multi-threaded use, and idmap restrictions.
- Dependencies/integration: uses `kselftest_harness.h`, `../filesystems/wrappers.h`, raw mount syscalls, `statx`, `move_mount`, `open_tree`, `fsopen/fsconfig/fsmount`, namespace syscalls, and an ext4 loopback image created via external `mkfs.ext4`/`mount`.
- Risks/study notes: this file is heavily ABI-focused and encodes subtle kernel invariants around anonymous mount namespaces and detached trees; it mutates `/mnt` and `/tmp` layouts extensively inside private namespaces, and several tests depend on support for newer syscalls or skip when unavailable.
