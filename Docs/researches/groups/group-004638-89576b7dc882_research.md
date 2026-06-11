## `sources/bpf-next/tools/testing/selftests/mseal_system_mappings/sysmap_is_sealed.c`
- Purpose: kselftest that checks whether well-known system mappings in `/proc/self/smaps` carry the `VmFlags: ... sl` seal marker when `KCONFIG_MSEAL_SYSTEM_MAPPINGS=y`.
- Important symbols/config: `VMFLAGS`, `MSEAL_FLAGS`, `FIXTURE_VARIANT_ADD` entries for `[vdso]`, `[vvar]`, `[sigpage]`, `[vectors]`, `[uprobes]`, and `[stack]`; uses `kselftest_harness`.
- Dependencies/integration: reads `/proc/self/smaps` directly and plugs into the selftest harness via `TEST_F(basic, check_sealed)` and `TEST_HARNESS_MAIN`.
- Risks/study notes: `has_mapping()` consumes the shared `FILE *` to EOF, so `mapping_is_sealed()` then starts from the wrong cursor position; `mapping_is_sealed()` also ignores its `name` argument entirely. As written, this test likely under-checks or misreports sealing state.

## `sources/bpf-next/tools/testing/selftests/namespaces/Makefile`
- Purpose: build manifest for namespace selftests in this directory.
- Important symbols/config: `CFLAGS += -Wall -O0 -g $(KHDR_INCLUDES) $(TOOLS_INCLUDES)`, `LDLIBS += -lcap`, and `TEST_GEN_PROGS := ...` enumerating all test binaries.
- Dependencies/integration: includes `../lib.mk`; several targets declare an extra dependency on `../filesystems/utils.c`, matching test files that use helper routines from that subtree.
- Risks/study notes: build depends on libcap and the shared selftests infrastructure; the explicit per-target `utils.c` dependency list is manual, so new helper users can be missed if the list is not updated.

## `sources/bpf-next/tools/testing/selftests/namespaces/cred_change_test.c`
- Purpose: exercises user-namespace active-reference tracking across credential changes such as `setuid`, `setgid`, `setresuid`, `setfsuid`, nested user namespaces, and rapid mixed credential churn.
- Important symbols/config: repeated `struct ns_id_req` setup with `ns_type = CLONE_NEWUSER`; helpers `get_userns_fd()`, `sys_listns()`, `NS_GET_ID`; tests center on namespace visibility before/after child exit.
- Dependencies/integration: uses `../filesystems/utils.h` for namespace-setup helpers, `wrappers.h` for the raw `listns` syscall wrapper, and the kselftest harness for assertions/logging.
- Risks/study notes: many child-side credential syscalls ignore `EPERM`, so the suite often proves “no leak if calls fail or succeed” rather than exact credential-transition behavior. Active-state is checked explicitly in only some cases; other tests only validate post-exit disappearance.

## `sources/bpf-next/tools/testing/selftests/namespaces/file_handle_test.c`
- Purpose: validates `name_to_handle_at()`/`open_by_handle_at()` for nsfs objects, both for direct reopening of namespace files and for user-namespace isolation rules.
- Important symbols/config: `FD_NSFS_ROOT`, `MAX_HANDLE_SZ`, `AT_EMPTY_PATH`, many per-namespace tests (`net`, `uts`, `ipc`, `pid`, `mnt`, `user`, `cgroup`, `time`) plus `nsfs_open_flags`.
- Dependencies/integration: relies on nsfs file-handle ABI, `/proc/self/ns/*`, unshare-based namespace creation, and kselftest macros. Isolation tests create new user namespaces, write `uid_map`/`gid_map`, then expect `ESTALE` reopening parent handles from a different user namespace.
- Risks/study notes: code is highly repetitive and stateful; mapping writes and some helper setup steps are only lightly checked. Several tests drop to `nobody`/`nogroup`, so correctness assumes per-test process isolation from the harness.

## `sources/bpf-next/tools/testing/selftests/namespaces/init_ino_test.c`
- Purpose: checks that `/proc/1/ns/*` inode numbers match the exported init-namespace constants from `linux/nsfs.h`.
- Important symbols/config: `struct ns_info namespaces[]` pairs names/paths with `IPC_NS_INIT_INO`, `UTS_NS_INIT_INO`, `USER_NS_INIT_INO`, `PID_NS_INIT_INO`, `CGROUP_NS_INIT_INO`, `TIME_NS_INIT_INO`, `NET_NS_INIT_INO`, `MNT_NS_INIT_INO`.
- Dependencies/integration: uses plain `stat()` on procfs namespace symlinks/files and reports through `kselftest_harness`.
- Risks/study notes: strict ABI check on inode constants; unavailable namespaces are skipped only on `ENOENT`. The unusual `ASSERT_*` formatting is worth reading alongside harness macro definitions when studying control flow.

## `sources/bpf-next/tools/testing/selftests/namespaces/listns_efault_test.c`
- Purpose: stresses `listns()` fault handling when the destination buffer is invalid or becomes invalid mid-copy, while namespaces are concurrently being destroyed.
- Important symbols/config: mmap/munmap page-boundary tricks to force partial faults; `create_child()` and pidfd signaling for a tight iterator loop; mount-namespace churn via `CLONE_NEWNS`.
- Dependencies/integration: depends on `wrappers.h` for `sys_listns()`, pidfd helpers from `../pidfd/pidfd.h`, and namespace helpers from the selftests tree.
- Risks/study notes: the racing tests mostly assert “no deadlock/oops/hang” rather than specific errno in the concurrent path. Child accounting uses `waitpid(-1, ...)`, which makes early iterator exit an important behavior to keep in mind when studying failure modes.

## `sources/bpf-next/tools/testing/selftests/namespaces/listns_pagination_bug.c`
- Purpose: minimal reproducer for a filtered-pagination `listns()` bug that previously caused KASAN out-of-bounds access.
- Important symbols/config: `req.ns_type = CLONE_NEWUSER`, first batch of 3 IDs, then `req.ns_id = first_batch[2]` for the continuation call; comments name `lookup_ns_id_at()`/`do_listns()` as the buggy path.
- Dependencies/integration: uses `setup_userns()` to manufacture multiple user namespaces and `sys_listns()` to hit the paginated lookup path.
- Risks/study notes: assertions are intentionally light; the key property is “second paginated call does not crash/fail.” Child readiness signaling writes an uninitialized byte, which is harmless here but sloppy.

## `sources/bpf-next/tools/testing/selftests/namespaces/listns_permissions_test.c`
- Purpose: verifies `listns()` visibility rules for unprivileged callers, `CAP_SYS_ADMIN` inside user namespaces, sibling isolation, `LISTNS_CURRENT_USER`, parent/child user-namespace relationships, and capability dropping.
- Important symbols/config: `LISTNS_CURRENT_USER`, `NS_GET_ID`, `setup_userns()`, libcap APIs (`cap_get_proc`, `cap_set_proc`), and `prctl(PR_SET_NO_NEW_PRIVS, ...)`.
- Dependencies/integration: links with `-lcap` via the directory `Makefile`; uses raw `listns()` wrapper plus selftest harness.
- Risks/study notes: many tests accept coarse success conditions like “at least N namespaces” rather than exact membership. Capability mutation and repeated nested `setup_userns()` calls make behavior strongly dependent on helper semantics and kernel policy.

## `sources/bpf-next/tools/testing/selftests/namespaces/listns_test.c`
- Purpose: main functional smoke suite for the `listns()` syscall.
- Important symbols/config: covers unified listing, type filtering, pagination, `LISTNS_CURRENT_USER`, activity-only semantics, specific owner userns listing, multi-type filters, hierarchical visibility, and basic invalid-input handling through `struct ns_id_req`.
- Dependencies/integration: uses `wrappers.h` for the syscall wrapper, `../filesystems/utils.h` for helper setup, and manually packs `struct nsfs_file_handle` for limited reopen/type verification.
- Risks/study notes: some tests are mostly logging-oriented and only lightly constrain counts or exact outputs. Manual handle construction couples the suite to nsfs binary layout assumptions.

## `sources/bpf-next/tools/testing/selftests/namespaces/ns_active_ref_test.c`
- Purpose: exhaustive lifecycle/regression suite for namespace active-reference counting, reopenability, parent propagation, bind mounts, open FDs, threads, and mixed namespace ownership.
- Important symbols/config: `FD_NSFS_ROOT`, `FILEID_NSFS`, manual `struct nsfs_file_handle` packing, `setup_userns()`, `get_userns_fd()`, `NS_GET_USERNS`, thread helper structs and worker functions.
- Dependencies/integration: this is the heaviest consumer of nsfs handle ABI and namespace helper routines in the directory; it complements `listns` tests by checking reopen semantics directly with `open_by_handle_at()`.
- Risks/study notes: very timing-sensitive and stateful, with many `fork()`/`pthread`/`usleep()` orderings. Several tests assume `ns_id` plus `handle_type` is sufficient to resurrect namespaces, so this file is a good place to study the intended nsfs handle contract.

## `sources/bpf-next/tools/testing/selftests/namespaces/nsid_test.c`
- Purpose: validates namespace ID ioctls across mount, cgroup, IPC, UTS, user, time, PID, and network namespaces; network tests also compare against `SO_NETNS_COOKIE`.
- Important symbols/config: fixture `nsid` tracks a paused child for cleanup; uses `NS_GET_ID`, `NS_GET_MNTNS_ID`, and `getsockopt(..., SO_NETNS_COOKIE, ...)`.
- Dependencies/integration: uses `/proc/<pid>/ns/*` observation, `unshare()`, `setns()`, and pause-based child lifetime control under the kselftest harness.
- Risks/study notes: permission failures are skipped, so effective coverage is environment-dependent. `netns_separate` mutates the parent process into the child netns and then tries to return, which is an important state transition to verify when debugging failures.

## `sources/bpf-next/tools/testing/selftests/namespaces/regression_pidfd_setns_test.c`
- Purpose: regression coverage for the `setns(pidfd, ...)` active-reference race described in the file comment.
- Important symbols/config: `create_child()`, pidfds, `setns(pidfd, CLONE_NEWUTS | CLONE_NEWIPC)`, SIGCHLD set to `SIG_IGN`, and socketpair-based readiness signaling.
- Dependencies/integration: depends on the pidfd helper library and the namespace selftest harness; comments tie the scenario directly to a specific kernel fix.
- Risks/study notes: these tests do not assert that `setns()` succeeds or returns a specific errno, so they function more as “should not warn/crash/underflow” regressions than behavioral API tests. Global `SIGCHLD` disposition changes can affect the rest of the test process.

## `sources/bpf-next/tools/testing/selftests/namespaces/siocgskns_test.c`
- Purpose: validates `SIOCGSKNS` for basic lookup, namespace lifetime via socket FDs, cross-`setns` behavior, listns visibility, nsfs file-handle reopening, and deep resurrection of inactive namespace owner chains.
- Important symbols/config: `SIOCGSKNS`, `FD_NSFS_ROOT`, `FILEID_NSFS`, `NS_GET_ID`, `NS_GET_USERNS`, SCM_RIGHTS socket passing, and the final multi-level `userns_L1 -> userns_L2 -> userns_L3 -> net_L3A` resurrection scenario.
- Dependencies/integration: bridges socket-owned network namespace semantics with `listns()` and `open_by_handle_at()` behavior; this is the directory’s most complete integration test across namespace APIs.
- Risks/study notes: semantics are subtle. Some tests assume a distinction between socket reachability and explicit active references from returned namespace FDs, so this file is especially useful when studying kernel resurrection rules or mismatched lifetime expectations.

## `sources/bpf-next/tools/testing/selftests/namespaces/stress_test.c`
- Purpose: load-oriented stress coverage for active-reference cleanup and `listns()` correctness under churn.
- Important symbols/config: rapid create/destroy loops, concurrent workers, mixed namespace types, nested userns creation via `get_userns_fd()`, and pagination with small batch sizes.
- Dependencies/integration: uses the same `setup_userns()`/`sys_listns()`/kselftest building blocks as the functional suites, but focuses on baseline-vs-after counts and high concurrency.
- Risks/study notes: most pass criteria are “return to baseline count” or “no duplicates,” so transient corruption could evade detection. Synchronization frequently uses socketpairs and short sleeps; failures can be noisy and environment-sensitive.

## `sources/bpf-next/tools/testing/selftests/namespaces/wrappers.h`
- Purpose: local ABI shim for the `listns` syscall.
- Important symbols/config: hard-coded `__NR_listns` fallbacks for alpha and MIPS ABIs, defaulting to `470` elsewhere; `sys_listns()` is a thin `syscall()` wrapper over `struct ns_id_req`.
- Dependencies/integration: included by most namespace tests here so they can exercise a newer syscall before libc exposes a stable wrapper.
- Risks/study notes: the syscall-number table is architecture-sensitive and incomplete by design. Callers usually store the return value in `ssize_t`, but the wrapper returns `int`, so the interface is assuming kernel results stay within that range.
