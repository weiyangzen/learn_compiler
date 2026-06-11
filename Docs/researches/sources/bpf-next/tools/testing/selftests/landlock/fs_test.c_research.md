# Research: sources/bpf-next/tools/testing/selftests/landlock/fs_test.c

Source group: `group-004631-33d615174cd8`
Grouped report: `Docs/researches/groups/group-004631-33d615174cd8_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/fs_test.c`
Purpose: monolithic Landlock filesystem selftest suite. It builds synthetic directory/mount topologies, applies Landlock rulesets/layers, and asserts exact syscall outcomes for open/exec/truncate/ioctl/mount/reparent/link/rename/audit behavior. This is both ABI coverage and regression protection for subtle VFS + mount namespace + disconnected-path interactions.

Important symbols and configuration:
- Syscall shims: `renameat2()`, `open_tree()`, `sys_execveat()` cover newer kernel APIs without libc dependency.
- Topology constants: `dir_s*d*`, `file*_s*d*`, `TMP_DIR`, plus overlay/bind/disconnected-path trees model nested dirs, mount points, bind mounts, overlayfs, and renamed/disconnected branches.
- Access masks: `ACCESS_FILE`, `ACCESS_ALL`, `ACCESS_RO`, `ACCESS_RW` centralize Landlock right combinations used across tests.
- Ruleset helpers: `add_path_beneath()`, `create_ruleset()`, `enforce_fs()` abstract `landlock_create_ruleset()`, `landlock_add_rule()`, and enforcement layering.
- Layout helpers: `prepare_layout[_opt]()`, `cleanup_layout()`, `create_layout1()`, `remove_layout1()`, `mkdir_parents()`, `remove_path()` create and tear down isolated mount namespaces and test files.
- Core test helpers: `test_open[_rel]()`, `test_rename*()`, `test_exchange*()`, `test_truncate()`, `test_ftruncate()`, `open_proc_fd()`, `ioctl_error()` normalize syscall result checking to errno values.
- Fixtures/variants: `layout0`, `layout1`, `ftruncate`, `ioctl`, `scoped_domains`, `coredump`, `layout1_bind`, `layout2_overlay`, `layout3_fs`, `layout4_disconnected_leafs`, `layout5_disconnected_branch`, `audit_layout1`. Variants parameterize filesystem type, handled/allowed rights, and expected errno matrices.

Dependencies visible in this file:
- Kernel/user ABI headers: `linux/landlock.h`, `linux/fs.h`, `linux/mount.h`, `linux/fiemap.h`, `linux/magic.h`, `linux/fcntl.h`.
- Syscalls and kernel features: mount namespaces, `pivot_root`, `move_mount`, bind mounts, overlayfs, procfs/sysfs/cgroup2/ramfs/tmpfs, memfd, UNIX sockets, audit subsystem, `AT_EXECVE_CHECK`.
- Test harness/support: `common.h`, `audit.h`, `scoped_base_variants.h`; macros like `FIXTURE`, `TEST_F_FORK`, `ASSERT_*`, `EXPECT_*`, capability helpers such as `set_cap()`, `drop_caps()`, `enforce_ruleset()` come from those support headers.

Integration role:
- Lives in `tools/testing/selftests/landlock`, so it is a userspace conformance suite for kernel Landlock FS enforcement.
- Exercises both policy construction ABI (`landlock_create_ruleset`, `landlock_add_rule`) and runtime enforcement semantics across process inheritance, layered domains, mount topology changes, procfd access, ioctl filtering, and audit logging.
- Several tests explicitly lock in nuanced semantics: OR-union of overlapping rules within a layer, AND-style restriction across successive enforced layers, `REFER` default-deny on cross-parent operations, and path resolution for disconnected or covered mounts.

Risks and brittle areas:
- Extremely stateful and environment-sensitive: many tests require capabilities (`CAP_SYS_ADMIN`, `CAP_MKNOD`, `CAP_SETUID`, `CAP_AUDIT_CONTROL`) and specific kernel config/filesystem support; skipped tests mitigate this only partially.
- Errno-based assertions are exact and numerous; kernel-side semantic changes can break large swaths of the suite.
- Mount/disconnected-path cases are subtle and hard to reason about; helpers intentionally use renamed/bind-mounted FDs to catch regressions in inode vs path ancestry evaluation.
- Audit tests depend on regex matching of emitted records via `matches_log_fs[_extra]()`; formatting changes in audit output are a failure surface.
- Cleanup is defensive but complex; many setup paths do manual cleanup because fixture teardown is skipped on setup failure.

Study notes:
- Read in clusters rather than linearly: setup/helpers, access-right validation, layering semantics, topology-change tests, proc/ioctl/exec/truncate, then audit coverage.
- `layout1` is the main semantic playground; many later tests assume its three-subtree structure and one nested mount point.
- The disconnected-path fixtures (`layout1_bind`, `layout4_disconnected_leafs`, `layout5_disconnected_branch`) are the most kernel-internals-heavy parts; they test which ancestors still contribute rights after rename/bind/mount covering.
- Overlay tests distinguish “same visible content” from “same inode/object”: Landlock decisions are validated separately for lower, upper, and merged views.
- Audit tests mirror functional tests and are useful for understanding which blocked right the kernel reports for each syscall shape.
