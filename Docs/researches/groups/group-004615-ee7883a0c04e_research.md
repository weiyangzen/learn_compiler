## `sources/bpf-next/tools/testing/selftests/exec/load_address.c`
Purpose: selftest for executable load placement. It introspects the current program via `dl_iterate_phdr()` and checks whether the runtime load address respects ELF `PT_LOAD` alignment and whether `PT_INTERP` presence matches static-vs-dynamic expectations.

Important symbols/configuration: `struct Statistics`, `ExtractStatistics()`, `ksft_set_plan(4)`, `interp_needed = strstr(argv[0], ".static.") == NULL`. It also dumps `/proc/self/maps` for debugging context before validating alignment, power-of-two alignment, and effective load-address alignment.

Dependencies/integration: glibc dynamic loader APIs from `<link.h>`, ELF program header constants, and `kselftest.h`. It is a pure userspace probe used to validate kernel/loader behavior seen by exec selftests.

Risks/study notes: executable selection is encoded indirectly via filename substring `.static.`; that is brittle but intentional for test matrix naming. `dl_iterate_phdr()` assumes the main executable has empty `dlpi_name`, which is typical but platform/libc dependent. Good study target for how ELF phdrs surface into runtime loader metadata.

## `sources/bpf-next/tools/testing/selftests/exec/non-regular.c`
Purpose: verifies `execv()`/`fexecve()` error codes for non-regular file types: symlink, directory, block/char device, FIFO, and socket.

Important symbols/configuration: kselftest harness fixtures `file` and `sock`; per-variant setup through `FIXTURE_VARIANT_ADD`; helpers `setup_link`, `setup_dir`, `setup_node`, `setup_fifo`; `rm()` cleanup helper. Expected errno values are variant-specific (`ELOOP` for symlink, mostly `EACCES` otherwise).

Dependencies/integration: depends on `kselftest_harness.h`, filesystem object syscalls (`symlink`, `mkdir`, `mknod`, `mkfifo`), and `fexecve()` for socket testing. It is part of exec semantics coverage rather than filesystem functionality.

Risks/study notes: `mknod()` requires privilege and uses `SKIP` on `EPERM`, so coverage varies by runner. Symlink setup searches `/bin/true` then `/usr/bin/true`; path assumptions are limited but explicit. Good example of variant-driven harness structure in selftests.

## `sources/bpf-next/tools/testing/selftests/exec/null-argv.c`
Purpose: checks kernel handling of `execve()` when `argv` is `NULL` or empty; expected behavior is replacement with a single empty string so the new process sees `argc == 1` and `argv[0] == ""`.

Important symbols/configuration: `FORK(exec)` macro, `check_result()`, static `args[] = { NULL }`, `str[] = { "", NULL }`, and five test cases covering combinations of `argv`/`envp`. The process re-execs itself and distinguishes child-vs-runner mode by `argc`/`argv[0]`.

Dependencies/integration: uses `kselftest.h`, `fork`, `waitpid`, and `execve`. This is a targeted kernel ABI regression test for argument normalization during exec.

Risks/study notes: the binary is intentionally self-referential; failures are reported by exit status rather than richer state. The initial `argc` sanity checks also encode backward-compatibility expectations for older kernels.

## `sources/bpf-next/tools/testing/selftests/exec/recursion-depth.c`
Purpose: validates that a `#!` script whose interpreter points to itself fails with `ELOOP` rather than recursing indefinitely.

Important symbols/configuration: creates a private mount namespace, mounts `ramfs` on `/tmp`, writes `#! /tmp/1` into `/tmp/1`, then `execve()`s it and checks for `rv == -1 && errno == ELOOP`. `ksft_set_plan(1)` marks it as a single assertion test.

Dependencies/integration: namespace and mount syscalls (`unshare`, `mount`), standard file creation/write, and `kselftest.h`. It isolates side effects by remounting `/tmp` privately.

Risks/study notes: requires working mount namespace support and permission to `unshare(CLONE_NEWNS)`. The test intentionally depends on interpreter parsing in the kernel exec path, not userland shells.

## `sources/bpf-next/tools/testing/selftests/fchmodat2/Makefile`
Purpose: build recipe for the `fchmodat2` selftest.

Important symbols/configuration: `CFLAGS` enables warnings, debug info, AddressSanitizer, UBSan, and kernel headers via `$(KHDR_INCLUDES)`. GCC-only `-static-libasan` is added when `LLVM` is unset. `TEST_GEN_PROGS := fchmodat2_test`.

Dependencies/integration: includes `../lib.mk`, so it plugs into kselftest’s standard build/run framework. Sanitizers indicate this test is intended to catch userland misuse too, not only kernel failures.

Risks/study notes: sanitizer/static-link behavior differs by compiler, explicitly handled here. Useful as a small example of compiler-conditional sanitizer setup in selftests.

## `sources/bpf-next/tools/testing/selftests/fchmodat2/fchmodat2_test.c`
Purpose: exercises raw `fchmodat2` semantics on regular files and symlinks, especially `AT_SYMLINK_NOFOLLOW`.

Important symbols/configuration: syscall wrapper `sys_fchmodat2()`, temp fixture-like helpers `setup_testdir()`/`cleanup_testdir()`, `expect_mode()`, and test bodies `test_regfile()` and `test_symlink()`. Symlink mode expectations use full `st_mode` constants like `0120777` and `0120600`.

Dependencies/integration: direct syscall via `__NR_fchmodat2`, `fstatat(AT_SYMLINK_NOFOLLOW)`, `symlinkat`, `openat`, and `kselftest.h`. It validates both target-following and nofollow behavior.

Risks/study notes: cleanup has a likely bug path: `err_symlink`/`err_regfile` call `unlinkat(testdir->dfd, ...)` before `testdir->dfd` is assigned from local `dfd`. The symlink nofollow case is filesystem-dependent and converts unsupported behavior into `SKIP`, which is explicitly documented in comments.

## `sources/bpf-next/tools/testing/selftests/filelock/Makefile`
Purpose: minimal build rule for the OFD lock selftest.

Important symbols/configuration: `TEST_GEN_PROGS := ofdlocks`; includes `../lib.mk`.

Dependencies/integration: standard selftests plumbing only. No extra flags or libraries, implying plain libc/syscall usage.

Risks/study notes: nothing special beyond integration with the generic selftests make framework.

## `sources/bpf-next/tools/testing/selftests/filelock/ofdlocks.c`
Purpose: validates open-file-description lock behavior (`F_OFD_SETLK`/`F_OFD_GETLK`) for conflict detection and lock info reporting.

Important symbols/configuration: helpers `lock_set()` and `lock_get()` force `l_pid = 0` and `l_whence = SEEK_SET`, as required for OFD locks. The test uses two opens of the same file to compare cross-fd behavior and checks special `F_UNLCK` query semantics including `l_len == 0`.

Dependencies/integration: `fcntl` OFD lock commands and `kselftest.h`. It is a standalone userspace regression probe for kernel file locking semantics.

Risks/study notes: uses `assert()` and returns `-1` directly instead of full kselftest pass/fail accounting, so reporting style is older/inconsistent. It leaves more semantic intent in messages than in structured assertions. Good for understanding OFD vs classic POSIX lock query behavior.

## `sources/bpf-next/tools/testing/selftests/filesystems/Makefile`
Purpose: top-level build manifest for a heterogeneous filesystem selftest group.

Important symbols/configuration: `TEST_GEN_PROGS := devpts_pts file_stressor anon_inode_test kernfs_test fclog`, `TEST_GEN_PROGS_EXTENDED := dnotify_test`, and `CFLAGS += $(KHDR_INCLUDES)`. Extended designation likely marks slower/special-case tests.

Dependencies/integration: includes `../lib.mk`, tying these binaries into the selftests runner. This file defines the visible test inventory for this subtree.

Risks/study notes: only build orchestration is visible here; actual runtime privilege or namespace needs are scattered across the individual test files.

## `sources/bpf-next/tools/testing/selftests/filesystems/anon_inode_test.c`
Purpose: verifies that anon-inode-backed fscontext descriptors from `fsopen("tmpfs", 0)` reject operations that should not apply: `chown`, `chmod`, `execveat`, and reopening through `/proc/self/fd`.

Important symbols/configuration: four harness tests: `anon_inode_no_chown`, `anon_inode_no_chmod`, `anon_inode_no_exec`, `anon_inode_no_open`. Expected errors are `EOPNOTSUPP`, `EACCES`, and `ENXIO`.

Dependencies/integration: `kselftest_harness.h`, wrapper-provided `sys_fsopen()`, and procfs reopening. This is targeted at new mount API file descriptor behavior.

Risks/study notes: `dup2(fd_context, 500)` hardcodes descriptor `500`; fine for test isolation but not elegant. Good concise example of anon inode capability boundaries.

## `sources/bpf-next/tools/testing/selftests/filesystems/binderfs/Makefile`
Purpose: build rule for `binderfs_test`.

Important symbols/configuration: `CFLAGS += $(KHDR_INCLUDES) -pthread`, `TEST_GEN_PROGS := binderfs_test`, `include ../../lib.mk`.

Dependencies/integration: pthread linkage reflects threaded stress coverage in the test body.

Risks/study notes: none beyond normal kernel-header dependency.

## `sources/bpf-next/tools/testing/selftests/filesystems/binderfs/binderfs_test.c`
Purpose: broad binderfs coverage: privileged/unprivileged mount and device creation, feature-file presence, namespace/idmap setup, and a threaded stress regression for binderfs device lifetime/UAF fixes.

Important symbols/configuration: namespace helpers `change_mountns`, `change_userns`, `change_idmaps`; robust fd-close macro `close_prot_errno_disarm`; core workflow in `__do_binderfs_test`; threaded regression `binderfs_stress`; and tests `binderfs_test_privileged`/`binderfs_test_unprivileged`. It validates `BINDER_CTL_ADD`, `BINDER_VERSION`, binder device deletion, `binder-control` protection, and feature files.

Dependencies/integration: binder kernel UAPI headers, namespace syscalls, idmap writing via `/proc/<pid>/{uid,gid}_map`, pthreads, and kselftest harness. This is a heavy integration test of binderfs, user namespaces, mount namespaces, and binder device ioctls.

Risks/study notes: there is a likely dead local `size_t len;` in `__do_binderfs_test`; otherwise structure is deliberate. The stress test opens 1000 binder devices, unmounts binderfs, then issues `BINDER_VERSION` from multiple threads to probe post-unmount lifetime safety. A key study area is the parent/child synchronization for userns idmap installation over a socketpair.

## `sources/bpf-next/tools/testing/selftests/filesystems/devpts_pts.c`
Purpose: verifies `TIOCGPTPEER` behavior across normal `/dev/ptmx`, bind-mounted ptmx, invalid bind mounts, and non-standard `devpts` mount instances.

Important symbols/configuration: terminal helpers `terminal_dup2`, `terminal_set_stdfds`, `login_pty`; symlink inspection via `resolve_procfd_symlink`; main logic in `do_tiocgptpeer()`, `verify_ptmx_bind_mount()`, `verify_invalid_ptmx_bind_mount()`, and `verify_non_standard_devpts_mount()`.

Dependencies/integration: mount namespace isolation, `ioctl(TIOCGPTPEER/TIOCSCTTY)`, `unlockpt`, and direct `/proc/self/fd` link inspection. It is a targeted pty/devpts semantics test.

Risks/study notes: `verify_non_standard_devpts_mount()` unmounts `/dev/pts` and `/dev/ptmx` inside a private namespace, so it assumes enough privilege and isolation. The expected path check is prefix-based, not exact, because procfd symlink strings may vary.

## `sources/bpf-next/tools/testing/selftests/filesystems/dnotify_test.c`
Purpose: minimal dnotify sample/test that registers directory notifications and prints incoming events forever.

Important symbols/configuration: installs `SIGRTMIN + 1` handler capturing `si_fd`, opens `"."`, applies `F_SETSIG` and `F_NOTIFY` with `DN_MODIFY|DN_CREATE|DN_MULTISHOT`, then loops on `pause()`.

Dependencies/integration: legacy `fcntl` dnotify interface and realtime signals. It appears more like a manual/extended test binary than an automated assertion-driven selftest.

Risks/study notes: no cleanup, no exit path, no kselftest harness, and no pass/fail automation. Useful mainly as a compact illustration of old dnotify mechanics.

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/Makefile`
Purpose: build rules for three empty-mount-namespace tests.

Important symbols/configuration: `TEST_GEN_PROGS := empty_mntns_test overmount_chroot_test clone3_empty_mntns_test`, extra `LDLIBS += -lcap`, and explicit dependencies on `../utils.c`.

Dependencies/integration: `$(KHDR_INCLUDES)` and `$(TOOLS_INCLUDES)` indicate reliance on helper headers and syscall wrappers from neighboring filesystem selftests.

Risks/study notes: the explicit object dependencies show these tests share helper logic instead of duplicating namespace/capability code.

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/clone3_empty_mntns_test.c`
Purpose: exhaustive validation of `clone3()` support for `CLONE_EMPTY_MNTNS`, including flag interactions, capability requirements, resulting mount topology, setns behavior, and overmounting a `nullfs` root with `tmpfs`.

Important symbols/configuration: `clone3_empty_mntns()`, `clone3_empty_mntns_supported()`, macro-generated `TEST_CLONE3_FLAGS`, and many focused tests such as `with_clone_fs_fails`, `with_pidfd`, `mount_properties`, `child_overmount_tmpfs`, `repeated`, and `setns_into_child_mntns`. It treats `CLONE_EMPTY_MNTNS` as implying `CLONE_NEWNS` and expects one mount initially.

Dependencies/integration: clone3 selftest headers, `empty_mntns.h`, `utils.h`, `wrappers.h`, new mount API syscalls, `statmount`/`listmount`, and kselftest harness. This file is a kernel ABI contract test for a new namespace creation path distinct from `unshare()`.

Risks/study notes: many checks are encoded as child exit codes, so failures are precise but terse. The `child_overmount_tmpfs` path is especially important: it documents why path lookup on `"/"` does not automatically follow the overmount and why a mount fd plus `fchdir`/`chroot` is necessary.

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/empty_mntns.h`
Purpose: shared constants and a tiny helper for empty mount namespace tests.

Important symbols/configuration: fallback definitions for `UNSHARE_EMPTY_MNTNS` and `CLONE_EMPTY_MNTNS`; inline `count_mounts()` implemented with `listmount(LSMT_ROOT, ...)`. Includes `../statmount/statmount.h`.

Dependencies/integration: centralizes ABI flag values so tests can compile even if system headers lag kernel support. It is the common header for both `unshare` and `clone3` empty-mntns tests.

Risks/study notes: `count_mounts()` relies on a fixed `uint64_t list[4096]` buffer; enough for test scenarios but not a general-purpose helper.

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/empty_mntns_test.c`
Purpose: validates `UNSHARE_EMPTY_MNTNS` semantics via `unshare()`: support probing, flag combinations, capability gating, resulting single-mount topology, cwd reset, repeated unshare, `nullfs` root properties, and writable overmount via `tmpfs`.

Important symbols/configuration: `unshare_empty_mntns_supported()`, fixture `empty_mntns`, tests such as `basic`, `with_clone_newuser`, `many_source_mounts`, `cwd_reset`, `mount_properties`, `root_is_own_parent`, `overmount_tmpfs`, plus regression/control tests `invalid_flags`, `clone_newns_full_copy`, `other_ns_unaffected`.

Dependencies/integration: same shared helpers as the clone3 variant: `utils.h`, `wrappers.h`, `empty_mntns.h`, `statmount`, `listmount`, and new mount API syscalls. It covers the `unshare()` entrypoint specifically.

Risks/study notes: the user namespace case writes `/proc/self/{uid,gid}_map` manually instead of using shared helpers because ordering matters before mount namespace isolation. The comments around `nullfs` immutability and `ENOENT` are valuable ABI rationale.

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/overmount_chroot_test.c`
Purpose: tests behavior when a rootfs is replaced with tmpfs via `pivot_root`, a mountpoint is overmounted multiple times, and the process `chroot`s into the topmost layer.

Important symbols/configuration: `setup_root()` builds a private tmpfs-backed root and detaches the old root; `NR_OVERMOUNTS 5`; single test `overmount_chroot` records mount IDs per layer, writes layer markers, `chroot`s into `/newroot`, and verifies only the topmost marker remains visible.

Dependencies/integration: `enter_userns()`, mount namespace handling, `pivot_root`, `statmount`, and `count_mounts()` from `empty_mntns.h`. It complements empty-mount-namespace work by stressing overmount stack visibility after `chroot`.

Risks/study notes: cleanup is implicit via child exit rather than explicit unmount rollback. The test is useful for studying mount-layer hiding and mount-ID continuity across `chroot`.

## `sources/bpf-next/tools/testing/selftests/filesystems/epoll/Makefile`
Purpose: build rule for the epoll wakeup regression suite.

Important symbols/configuration: `LDLIBS += -lpthread`, `TEST_GEN_PROGS := epoll_wakeup_test`, and kernel header includes.

Dependencies/integration: threaded tests require pthreads; otherwise standard selftests integration.

Risks/study notes: none in the build file itself.

## `sources/bpf-next/tools/testing/selftests/filesystems/epoll/epoll_wakeup_test.c`
Purpose: very large regression matrix for epoll readiness/wakeup semantics across level-triggered vs edge-triggered monitoring, nested epoll graphs, poll-on-epoll interactions, multi-threaded waiters, race cases, and `epoll_pwait2`.

Important symbols/configuration: shared context `struct epoll_mtcontext`; helper waiters/emitters (`waiter_entry*`, `emitter_entry*`, `kill_timeout()`); direct syscall wrapper `sys_epoll_pwait2()`. Tests `epoll1` through `epoll64` systematically vary graph shape and waiting primitive. Later tests target specific races: `epoll59`, `epoll60`, `epoll61`, `epoll62`, `epoll63`, `epoll64`.

Dependencies/integration: `epoll`, `poll`, `socketpair`, `eventfd`, pthreads, signals, and kselftest harness. This is a behavioral ABI suite for epoll event propagation and missed-wakeup regressions.

Risks/study notes: some helper code ignores write return values beyond basic calls and uses busy-wait loops/`usleep`, so tests are timing-sensitive by design. The ASCII-art diagrams above each test are the primary map of intended topology; reading those first is the fastest way to navigate the file.

## `sources/bpf-next/tools/testing/selftests/filesystems/eventfd/Makefile`
Purpose: build rule for `eventfd_test`.

Important symbols/configuration: `LDLIBS += -lpthread`, `TEST_GEN_PROGS := eventfd_test`, `CFLAGS += $(KHDR_INCLUDES)`.

Dependencies/integration: although current visible tests are mostly single-threaded, pthread linkage keeps parity with the broader filesystem test style.

Risks/study notes: no unusual build logic.

## `sources/bpf-next/tools/testing/selftests/filesystems/eventfd/eventfd_test.c`
Purpose: validates basic `eventfd2` ABI: file flags, `fdinfo` reporting of semaphore mode, write/read size validation, non-semaphore accumulation, and semaphore decrement semantics.

Important symbols/configuration: `EVENTFD_TEST_ITERATIONS 100000`, `struct error` with `error_set()`, raw syscall wrapper `sys_eventfd2()`, `verify_fdinfo()`, and tests `eventfd_check_flag_*`, `eventfd_check_write`, `eventfd_check_read`, `eventfd_check_read_with_nonsemaphore`, `eventfd_check_read_with_semaphore`.

Dependencies/integration: `/proc/self/fdinfo`, `fcntl`, raw syscall numbers, and kselftest harness. This is a compact contract suite for core eventfd behavior.

Risks/study notes: the visible file uses `va_list`/`vsnprintf` but does not include `<stdarg.h>`; compilation may rely on transitive includes or fail depending on toolchain strictness. The large iteration count is intentional to validate exact counter behavior, not performance.

## `sources/bpf-next/tools/testing/selftests/filesystems/fat/Makefile`
Purpose: build and run manifest for FAT filesystem tests.

Important symbols/configuration: `TEST_PROGS := run_fat_tests.sh`, `TEST_GEN_PROGS_EXTENDED := rename_exchange`, and `CFLAGS += -O2 -g -Wall $(KHDR_INCLUDES)`.

Dependencies/integration: mixes a shell driver with a compiled helper. Integrated through `../../lib.mk`.

Risks/study notes: the shell script likely carries most environment assumptions; the makefile itself is straightforward.

## `sources/bpf-next/tools/testing/selftests/filesystems/fat/rename_exchange.c`
Purpose: tiny helper that calls `renameat2(..., RENAME_EXCHANGE)` to atomically swap two paths.

Important symbols/configuration: `print_usage()`, `main()` expecting exactly two arguments, and direct `renameat2()` call.

Dependencies/integration: used by `run_fat_tests.sh` against a loop-mounted VFAT image to probe filesystem support for exchange rename semantics.

Risks/study notes: intentionally minimal; no fallback if libc lacks `renameat2()` wrapper, so build/runtime assumes modern enough libc headers.

## `sources/bpf-next/tools/testing/selftests/filesystems/fat/run_fat_tests.sh`
Purpose: end-to-end FAT test driver that creates a 1 MiB loopback image, formats it as VFAT, mounts it, and checks `RENAME_EXCHANGE` behavior both in the mount root and across a subdirectory.

Important symbols/configuration: `create_loopback`, `mount_image`, `rename_exchange_test`, `rename_exchange_subdir_test`, `cleanup` trap. It uses `sudo` for mount and file operations and `sync -f` before content checks.

Dependencies/integration: external tools `mkfs.vfat`, `mount`, `umount`, `truncate`, `grep`, `tee`, and the compiled `rename_exchange` helper.

Risks/study notes: `mount_image()` and test operations require passwordless or interactive `sudo`; not self-contained for restricted CI. `cleanup()` uses `mountpoint -q` correctly before unmounting, but environment-specific failures will surface as shell exits because `set -euo pipefail` is enabled.

## `sources/bpf-next/tools/testing/selftests/filesystems/fclog.c`
Purpose: validates fscontext log behavior exposed through `read()` on `fsopen()` file descriptors: empty log, error message emission, persistence across `fsmount`, and `EMSGSIZE` semantics.

Important symbols/configuration: custom errno-aware assertion macros `ASSERT_ERRNO*`, fixture `ns` that isolates a mount namespace, and tests `fscontext_log_enodata`, `fscontext_log_errorfc`, `fscontext_log_errorfc_after_fsmount`, `fscontext_log_emsgsize`.

Dependencies/integration: fsopen/fsconfig/fsmount/move_mount libc wrappers, mount namespace setup, and kselftest harness. It focuses on the new mount API’s diagnostic channel rather than mount success itself.

Risks/study notes: the expected message string is exact (`"e tmpfs: Unknown parameter 'invalid-arg'\n"`), so kernel message wording changes would break the test. Useful for understanding how fscontext errors are buffered and consumed.

## `sources/bpf-next/tools/testing/selftests/filesystems/file_stressor.c`
Purpose: long-running stress test aimed at file lifetime/reference counting races involving `SLAB_TYPESAFE_BY_RCU`, especially while iterating `/proc/<pid>/fd` during intense open/close churn in other processes.

Important symbols/configuration: inline wrappers for new mount API syscalls; fixture `file_stressor`; setup mounts a tmpfs at `/slab_typesafe_by_rcu`; `TEST_F_TIMEOUT(..., 900 * 2)` forks opener and `getdents64` worker processes per CPU, loops for 15 minutes, then SIGKILLs them.

Dependencies/integration: namespaces, new mount API, `close_range`, raw `SYS_getdents64`, procfs fd directories, and kselftest harness. It is explicitly a stress/regression workload rather than a small deterministic unit test.

Risks/study notes: there are indexing mistakes in child loops: `self->pids_openers[i]` and `self->fd_proc_pid[i]` inside inner loops use the loop variable `i`, shadowing the outer/process index and likely corrupting semantics. Teardown assertions `!WIFEXITED(wstatus) || !WIFSIGNALED(wstatus)` are also odd because they accept many unintended states. High-value file for spotting concurrency-test fragility.

## `sources/bpf-next/tools/testing/selftests/filesystems/fsmount_ns/Makefile`
Purpose: build rule for `fsmount_ns_test`, explicitly linking shared `../utils.c`.

Important symbols/configuration: `TEST_GEN_PROGS := fsmount_ns_test`, `LDLIBS := -lcap`, custom compile rule `$(CC) $(CFLAGS) -o $@ $^ $(LDLIBS)`.

Dependencies/integration: depends on capability helpers from utils and on new mount API/syscall wrappers through included headers.

Risks/study notes: unlike many sibling makefiles, this one overrides the link rule explicitly, likely because the binary needs `utils.c` compiled in directly.

## `sources/bpf-next/tools/testing/selftests/filesystems/fsmount_ns/fsmount_ns_test.c`
Purpose: tests `fsmount()` with `FSMOUNT_NAMESPACE`, including namespace creation, mount enumeration, `setns`, mount attributes, capability requirements, and behavior inside user namespaces.

Important symbols/configuration: helpers `get_mnt_ns_id*`, `dump_mounts()`, `create_tmpfs_fd()`, several fixtures (`fsmount_ns`, `fsmount_ns_caps`, `fsmount_ns_userns`, `fsmount_ns_mount_attrs`), and variant matrix covering `FSMOUNT_NAMESPACE` and `FSMOUNT_CLOEXEC`. It also validates mount attributes like `MOUNT_ATTR_RDONLY`, `NOEXEC`, `NOSUID`, `NOATIME`.

Dependencies/integration: nsfs ioctl `NS_GET_MNTNS_ID`, `listmount`, `statmount`, new mount API wrappers, `utils.h` helpers like `enter_userns`, `setup_userns`, `caps_down`, and kselftest harness. This is strong coverage of a new mount-namespace-producing `fsmount` mode.

Risks/study notes: many tests treat `EINVAL` as “feature not supported,” which is correct for forward-compat probing but can mask other invalid-argument cases if kernel ABI changes. `umount_fails_einval` vs `umount_succeeds` clearly distinguish namespaces entered from a detached namespace fd versus one created in a conventional mount namespace.

## `sources/bpf-next/tools/testing/selftests/filesystems/fuse/Makefile`
Purpose: build rules for `fusectl_test` and helper binary `fuse_mnt`.

Important symbols/configuration: `TEST_GEN_PROGS := fusectl_test`, `TEST_GEN_FILES := fuse_mnt`, fallback `pkg-config fuse` discovery for headers/libs, and per-target augmentation of `CFLAGS`/`LDLIBS`.

Dependencies/integration: depends on libfuse development files; the helper binary is built as a supporting artifact rather than a primary test program.

Risks/study notes: uses older FUSE API conventions; system package differences are handled via `pkg-config` fallback paths.

## `sources/bpf-next/tools/testing/selftests/filesystems/fuse/fuse_mnt.c`
Purpose: simple in-memory FUSE filesystem used by `fusectl_test`; it exposes a single read-write file `/test`.

Important symbols/configuration: global `content`/`content_size`, path constant `test_path`, handlers `test_getattr`, `test_readdir`, `test_open`, `test_read`, `test_write`, `test_truncate`, and `struct fuse_operations memfd_ops`. `main()` is just `fuse_main()`.

Dependencies/integration: libfuse API version 26 and standard file-operation callbacks. It exists only to provide a controllable FUSE mount for control-filesystem testing.

Risks/study notes: `test_write()` updates `content_size` before checking whether `realloc()` returned `NULL`, so OOM can leave inconsistent global state. `offset > content_size` returns `-EINVAL`, making sparse writes unsupported by design.

## `sources/bpf-next/tools/testing/selftests/filesystems/fuse/fusectl_test.c`
Purpose: verifies that writing to `/sys/fs/fuse/connections/<id>/abort` aborts an active FUSE connection and makes subsequent file I/O fail with `ENOTCONN`.

Important symbols/configuration: fixture `fusectl`, helper `write_file()`, namespace/userns setup in `FIXTURE_SETUP`, FUSE daemon launch via `execlp("./fuse_mnt", ...)`, connection ID derived from `stat(...).st_dev`, and single test `abort`.

Dependencies/integration: relies on the helper FUSE filesystem, the mounted fusectl filesystem at `/sys/fs/fuse/connections`, user/mount namespace setup, and kselftest harness.

Risks/study notes: `waitpid(pid, &status, 0)` right after `fork()+execlp(fuse_mnt...)` assumes the helper exits quickly after arranging the mount; that is a specific contract of this helper usage. Connection identification through `st_dev` is test-specific and worth confirming against fusectl conventions when studying.

## `sources/bpf-next/tools/testing/selftests/filesystems/kernfs_test.c`
Purpose: verifies kernfs xattr behavior on a read-only sysfs file that should never carry xattrs.

Important symbols/configuration: two tests, `kernfs_listxattr` expecting `0` size and `kernfs_getxattr` expecting `ENODATA`, both on `/sys/kernel/warn_count`.

Dependencies/integration: `kselftest_harness.h`, `wrappers.h`, and xattr syscalls against sysfs. This is a small correctness test for kernfs attribute plumbing.

Risks/study notes: it relies on `/sys/kernel/warn_count` existing and remaining inherently xattr-free; the test is intentionally narrow.

## `sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/Makefile`
Purpose: build rules for mount-notify fanotify tests in host and user-namespace variants.

Important symbols/configuration: `TEST_GEN_PROGS := mount-notify_test mount-notify_test_ns`, `LDLIBS += -lcap`, and explicit `../utils.c` dependencies.

Dependencies/integration: requires tools and capability helpers because the tests exercise fanotify mount namespace marks and namespace setup.

Risks/study notes: no unusual logic beyond explicit shared-source linkage.

## `sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/mount-notify_test.c`
Purpose: tests fanotify mount namespace notifications (`FAN_MNT_ATTACH`/`FAN_MNT_DETACH`) for bind mounts, moves, propagation trees, `fsmount`, reparenting, `rmdir`-triggered detach, and `pivot_root`.

Important symbols/configuration: fixture `fanotify`; per-group `fanotify_init(FAN_REPORT_MNT | FAN_NONBLOCK, 0)`; helper parsers `expect_notify*`, `verify_mount_ids`, `check_mounted`, `setup_mount_tree`; and scenario tests `bind`, `move`, `propagate`, `fsmount`, `reparent`, `rmdir`, `pivot_root`.

Dependencies/integration: fanotify mount-namespace marks (`FAN_MARK_MNTNS`), `listmount`/`statmount`, chrooted tmpfs sandbox, and standard mount-manipulation syscalls. It validates the event model rather than the mounts alone.

Risks/study notes: only the first fanotify group is expected to retain marks; the others deliberately remove/flush them and must return `EAGAIN`. Event parsing assumes exactly one `fanotify_event_info_mnt` payload per event, matching the tested reporting mode.

## `sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/mount-notify_test_ns.c`
Purpose: same mount-notify event scenarios as the host variant, but explicitly from inside a user namespace and with extra permission checks on fanotify mark scope.

Important symbols/configuration: fixture stores both `orig_ns_fd` and `ns_fd`; setup verifies fanotify can mark the tmpfs inside the new userns but cannot mark the original root filesystem or original mount namespace. Test bodies mirror `mount-notify_test.c`.

Dependencies/integration: `setup_userns()` from `utils.h`, fanotify mark types `FAN_MARK_FILESYSTEM`, `FAN_MARK_MOUNT`, `FAN_MARK_INODE`, and mount-namespace notifications. This variant validates access-control boundaries in addition to event delivery.

Risks/study notes: structure is intentionally duplicated rather than abstracted, so differences are easy to audit: primarily setup-time authorization checks. Good comparison file for namespace-sensitive fanotify behavior.

## `sources/bpf-next/tools/testing/selftests/filesystems/move_mount/Makefile`
Purpose: build rule for `move_mount_test`, linking shared filesystem utilities.

Important symbols/configuration: `TEST_GEN_PROGS := move_mount_test`, `LDLIBS += -lcap`, explicit dependency on `../utils.c`.

Dependencies/integration: targets tests around new mount API semantics and namespace capability helpers.

Risks/study notes: straightforward.

## `sources/bpf-next/tools/testing/selftests/filesystems/move_mount/move_mount_test.c`
Purpose: validates `MOVE_MOUNT_BENEATH`, especially on rootfs and on locked overmount stacks, including lock transfer (`MNT_LOCKED`) and containment invariants after mount-beneath operations.

Important symbols/configuration: fallback `MOVE_MOUNT_BENEATH`, helper `get_unique_mnt_id_fd()`, setup helpers `setup_locked_overmount()` and `create_detached_tmpfs()`, and tests covering rootfs success/failure cases, chroot interactions, locked transfer, and non-rootfs locked overmount behavior.

Dependencies/integration: new mount API wrappers (`sys_open_tree`, `sys_move_mount`, `sys_fsopen`, `sys_fsmount`), `setup_userns()`, `statmount`, `statx(STATX_MNT_ID_UNIQUE)`, and kselftest harness. It targets a subtle kernel mount-stack feature rather than generic move-mount use.

Risks/study notes: comments clearly encode the security model: lock transfer must preserve containment while allowing the displaced mount to be detached. This file is particularly useful for studying how user namespaces interact with mount locking and overmount stacks.

## `sources/bpf-next/tools/testing/selftests/filesystems/nsfs/Makefile`
Purpose: build manifest for nsfs-related tests.

Important symbols/configuration: `TEST_GEN_PROGS := owner pidns iterate_mntns`, with `CFLAGS := -Wall -Werror`.

Dependencies/integration: uses the shared selftests make framework without extra libraries. `-Werror` makes code cleanliness part of the build contract here.

Risks/study notes: stricter warning policy than many sibling makefiles.

## `sources/bpf-next/tools/testing/selftests/filesystems/nsfs/iterate_mntns.c`
Purpose: tests nsfs ioctl-based mount-namespace iteration: retrieving namespace info, walking forward/backward through namespaces, and ensuring unrelated autofs ioctls are rejected.

Important symbols/configuration: `struct mnt_ns_info`, ioctl numbers `NS_MNT_GET_INFO`, `NS_MNT_GET_NEXT`, `NS_MNT_GET_PREV`, fixture storing 11 namespace fds/IDs, helper `mntns_in_list()`, and tests `iterate_all_forward`, `iterate_all_backwards`, `iterate_forward`, `iterate_backward`, `nfs_valid_ioctl`.

Dependencies/integration: requires repeated `unshare(CLONE_NEWNS)`, nsfs ioctls on `/proc/self/ns/mnt`, and kselftest harness. It validates ordering/traversal behavior in the namespace filesystem.

Risks/study notes: the tests assume enough namespace objects exist from the setup-created chain and that iteration order is stable relative to that chain. The final ioctl test confirms type-specific ioctl rejection with `ENOTTY`.

## `sources/bpf-next/tools/testing/selftests/filesystems/nsfs/owner.c`
Purpose: verifies `NS_GET_USERNS` ownership lookup across namespaces and permission behavior after entering a new user namespace.

Important symbols/configuration: custom `pr_err` macro, `NS_GET_USERNS` ioctl number, child that unshares `CLONE_NEWUTS | CLONE_NEWUSER`, and inode comparisons between returned namespace fds and `/proc/<pid>/ns/user`.

Dependencies/integration: raw namespace ioctls, `/proc` namespace files, `prctl(PR_SET_PDEATHSIG)`, and manual fork/signal cleanup. It is a simple standalone ABI probe, not harness-based.

Risks/study notes: the pipe is used only as a one-way lifetime barrier; parent reads EOF after child closes both ends. There is a likely typo bug: after `init_uns = ioctl(uns, NS_GET_USERNS);`, the error check tests `if (uns < 0)` instead of `init_uns < 0`.

## `sources/bpf-next/tools/testing/selftests/filesystems/nsfs/pidns.c`
Purpose: verifies `NS_GET_PARENT` on PID and user namespaces created via `clone(CLONE_NEWUSER | CLONE_NEWPID)`.

Important symbols/configuration: `struct cr_clone_arg` provides a manually aligned clone stack, infinite-loop `child()`, ioctls `NS_GET_USERNS` and `NS_GET_PARENT`, and loop over namespace types `"pid"` and `"user"` comparing returned parent namespace inode against `/proc/self/ns/<type>`.

Dependencies/integration: raw `clone`, namespace ioctls, procfs namespace files, and manual cleanup by `SIGKILL`. It is another direct nsfs ABI test without the kselftest harness.

Risks/study notes: after obtaining a parent namespace fd, a second `NS_GET_PARENT` is expected to fail with `EPERM`, encoding the traversal boundary. The explicit manual stack setup is a useful reminder that this older test does not use `clone3()` helpers.

## `sources/bpf-next/tools/testing/selftests/filesystems/open_tree_ns/Makefile`
Purpose: build rule for `open_tree_ns_test`.

Important symbols/configuration: `TEST_GEN_PROGS := open_tree_ns_test`, `LDLIBS := -lcap`, `CFLAGS += -Wall -O0 -g $(KHDR_INCLUDES) $(TOOLS_INCLUDES)`, and explicit link rule against `../utils.c`.

Dependencies/integration: indicates an `open_tree` namespace test exists elsewhere, but only the build recipe is visible here.

Risks/study notes: with only the makefile visible, the main study signal is that this test depends on shared capability/namespace helpers and is kept unoptimized (`-O0`) for debugging friendliness.
