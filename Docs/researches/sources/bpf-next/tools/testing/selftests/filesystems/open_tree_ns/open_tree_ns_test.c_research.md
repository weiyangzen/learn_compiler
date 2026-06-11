# Research: sources/bpf-next/tools/testing/selftests/filesystems/open_tree_ns/open_tree_ns_test.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/open_tree_ns/open_tree_ns_test.c`
Purpose: kselftest coverage for `open_tree(OPEN_TREE_NAMESPACE)`, validating namespace creation, `setns()`, mount enumeration, privilege gating, userns behavior, unmount semantics, and unbindable mount handling.

Important symbols/configuration: local fallback `#define OPEN_TREE_NAMESPACE (1 << 1)`; helpers `get_mnt_ns_id*()`, `dump_mounts()`, `log_mount()`; fixtures `open_tree_ns`, `open_tree_ns_caps`, `open_tree_ns_userns`, `open_tree_ns_unbindable`; variants exercise root/subdir/recursive/invalid flag combinations. Uses `listmount()`/`statmount()` to inspect new namespaces and expects `EINVAL` when the kernel lacks support.

Dependencies: `../wrappers.h` for raw mount API syscalls, `../statmount/statmount.h` for `statmount`/`listmount`, `../utils.h` for userns/cap helpers, `kselftest_harness.h` for fixtures/assertions, `linux/nsfs.h` for `NS_GET_MNTNS_ID`.

Integration role: sits at the boundary between new mount API (`open_tree`, `move_mount`-style semantics), namespace introspection UAPI, and privilege model. It also implicitly validates behavior important to container/userns setups.

Risks: tests are environment-sensitive: mount topology, `/tmp`/`/run` availability, root vs unprivileged execution, and kernel feature skew (`ENOSYS`/`EINVAL`) drive many `SKIP`s. `umount_*` cases rely on precise kernel policy differences between userns-created namespace trees and `MS_SLAVE`-prepared trees.

Study notes: the most interesting cases are `requires_cap_sys_admin`, `create_in_userns`, and the paired `umount_fails_einval` / `umount_succeeds`, which encode expected lifecycle restrictions for detached namespace-backed trees. Unbindable coverage also documents recursive copy dropping semantics.
