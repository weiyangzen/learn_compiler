## `sources/bpf-next/tools/testing/selftests/mm/uffd-common.c`
- Purpose: shared userfaultfd selftest runtime for memory setup, fault handling, polling, and cleanup across anon/shmem/hugetlb cases. Core globals are `uffd_test_ops` and `uffd_test_case_ops`, which act as strategy tables selected by callers.
- Important symbols: `area_mutex()`/`area_count()` define the per-page test layout; `uffd_mem_fd_create()` builds backing memfds; `anon_*`, `shmem_*`, `hugetlb_*` implement allocation/release/alias policies; `uffd_test_ctx_init()` and `uffd_test_ctx_clear()` own lifecycle; `uffd_handle_page_fault()`, `uffd_poll_thread()`, `__copy_page()`, `move_page()`, `wp_range()`, `continue_range()` drive UFFD ioctls and event handling.
- Dependencies/integration: uses `uffd-common.h`, `vm_util.h`, `pthread`, `poll`, `mmap`, `madvise`, `memfd_create`, `ioctl(UFFDIO_*)`, and helper wrappers `uffd_register()`/`uffd_unregister()` from `vm_util.c`. Higher-level tests (`uffd-stress.c`, `uffd-unit-tests.c`, `uffd-wp-mremap.c`) build on this file.
- Risks/study notes: many paths exit hard via `err()`, so failures are fatal rather than recoverable; alias mappings are critical for minor-fault and shmem/hugetlb behavior; comments document subtle THP/VMA merge races and deliberate `-EEXIST` retry/error-path coverage, which are key to understanding why release/retry logic looks redundant.

## `sources/bpf-next/tools/testing/selftests/mm/uffd-common.h`
- Purpose: common ABI-facing header for userfaultfd selftests, collecting libc/kernel headers, error macros, shared structs, and function prototypes.
- Important symbols/config: `UFFD_FLAGS` defaults to `O_CLOEXEC | O_NONBLOCK | UFFD_USER_MODE_ONLY`; `struct uffd_global_test_opts` carries mappings, page geometry, pipefds, UFFD fd/flags, feature toggles, and synchronization state; `struct uffd_args`, `struct uffd_test_ops`, and `struct uffd_test_case_ops` define the pluggable test model.
- Dependencies/integration: includes `linux/userfaultfd.h`, `linux/mman.h`, `pthread.h`, `kselftest.h`, and `vm_util.h`; declares extern ops objects implemented in `uffd-common.c`.
- Risks/study notes: `_err`/`err` macros capture `errno` and terminate quickly, so callers assume invariant-preserving fatal errors; the layout assumptions behind `area_mutex()`/`area_count()` and the `TEST_*` memory-type constants are foundational to the rest of the suite.

## `sources/bpf-next/tools/testing/selftests/mm/uffd-stress.c`
- Purpose: long-running stress test that repeatedly “bounces” page ownership from `area_src` to `area_dst` under concurrent userfaultfd servicing, background copying, and lock/counter verification.
- Important symbols/config: bounce mode bits (`BOUNCE_RANDOM`, `BOUNCE_RACINGFAULTS`, `BOUNCE_VERIFY`, `BOUNCE_POLL`); thread roles `locking_thread()`, `uffd_read_thread()`/`uffd_poll_thread()`, `background_thread()`; `userfaultfd_stress()` owns registration, per-bounce setup, verification, and source/destination swapping.
- Dependencies/integration: relies heavily on `uffd-common.*` for memory setup and fault servicing, `vm_util` helpers for page-size/hugetlb queries, `ksft_*` for skips/messages, and `getrandom()` for randomized page selection.
- Risks/study notes: correctness depends on the exact ordering of `release_pages()`, registration, and swapping to avoid stale zeropages or THP/VMA merge artifacts; `parse_test_type_arg()` also probes kernel feature availability and downgrades write-protect testing when unsupported.

## `sources/bpf-next/tools/testing/selftests/mm/uffd-unit-tests.c`
- Purpose: targeted userfaultfd feature/ABI regression suite covering API negotiation, write-protect inheritance, minor faults, event delivery, poison/move/zeropage ioctls, mmap-change races, and registration ioctl bitmasks.
- Important symbols/config: `mem_types[]` enumerates anon/shmem/hugetlb variants; `uffd_tests[]` is the central manifest binding test names to handlers, memory targets, required `UFFD_FEATURE_*` bits, and optional allocation hooks; helpers like `pagemap_test_fork()`, `uffd_minor_test_common()`, `uffd_move_test_common()`, and `uffd_mmap_changing_test()` encode the nuanced scenarios.
- Dependencies/integration: combines `uffd-common.*`, `vm_util.*`, kernel `gup_test` debug ABI, `pagemap`, `madvise`, `fork`, signal handling, and kselftest counters. `main()` iterates every test across compatible memory types and initializes `uffd_test_ops`/`uffd_test_case_ops` per case.
- Risks/study notes: many tests are feature-gated and intentionally skip on old kernels or missing debug facilities; several checks validate kernel-side error propagation (`-EAGAIN`, `-EEXIST`) rather than success paths, so the negative assertions are part of the API contract.

## `sources/bpf-next/tools/testing/selftests/mm/uffd-wp-mremap.c`
- Purpose: verifies that `uffd-wp` state is cleared after `mremap()` when `UFFD_FEATURE_EVENT_REMAP` is not involved, across base pages, THP-sized folios, swapped pages, and hugetlb.
- Important symbols/config: `detect_thp_sizes()`, `mmap_aligned()`, `alloc_one_folio()`, `check_uffd_wp_state()`, `range_is_swapped()`, and `test_one_folio()`; `testcases[]` drives the matrix of page size/private/swap/hugetlb combinations.
- Dependencies/integration: depends on `thp_settings.h`, pagemap helpers from `vm_util`, and UFFD registration/open helpers from `uffd-common`. Uses kselftest plan/result APIs directly.
- Risks/study notes: THP handling temporarily mutates system THP settings and restores them; swap-dependent cases can skip if `MADV_PAGEOUT` is ineffective; `mmap_aligned()` is essential because the test wants remap targets aligned to folio size.

## `sources/bpf-next/tools/testing/selftests/mm/va_high_addr_switch.c`
- Purpose: exercises `mmap()` placement semantics around the “high address switch” boundary used on supported 5-level-address-space architectures.
- Important symbols/config: address markers `ADDR_MARK_128TB/256TB`, `HIGH_ADDR_128TB/256TB`; runtime-built `testcases` and `hugetlb_testcases`; `testcases_init()` adjusts thresholds for arm64 LPA2-related layout differences; `run_test()` validates returned addresses and faults them in with `memset()`.
- Dependencies/integration: uses `vm_util.h` for hugepage sizing and `kselftest.h` for return codes; hugetlb cases are optionally triggered by the wrapper script.
- Risks/study notes: architecture gating is explicit in `supported_arch()` and `high_address_present()`; success criteria vary by testcase (`low_addr_required`, `keep_mapped`) and intentionally model both hint-based and `MAP_FIXED` behavior.

## `sources/bpf-next/tools/testing/selftests/mm/va_high_addr_switch.sh`
- Purpose: wrapper that checks kernel/CPU prerequisites and provisions enough hugepages before running `va_high_addr_switch --run-hugetlb`.
- Important symbols/config: `ksft_skip=4`; architecture-specific checks in `check_supported_x86_64()` and `check_supported_ppc64()` inspect `/proc/config.gz` or `/boot/config-*`, CPU flags/MMU mode, and hugepage availability; `save_nr_hugepages()`/`restore_nr_hugepages()`/`setup_nr_hugepages()` manage `/proc/sys/vm/nr_hugepages`.
- Dependencies/integration: orchestrates the C test binary and depends on runtime kernel config files, `/proc/meminfo`, `/proc/cpuinfo`, and writable hugepage sysctls.
- Risks/study notes: this script mutates system hugepage counts and tries to restore them; failures are intentionally converted into kselftest skip semantics rather than hard failure when the platform cannot support the scenario.

## `sources/bpf-next/tools/testing/selftests/mm/vm_util.c`
- Purpose: shared MM selftest utility library covering pagemap inspection, hugepage/smaps queries, sysfs/procfs helpers, UFFD register wrappers, KSM control, and misc VM convenience functions.
- Important symbols/config: pagemap readers (`pagemap_get_entry()`, `pagemap_is_*()`), `read_pmd_pagesize()`, `check_huge_*()`, `default_huge_page_size()`, `detect_hugetlb_page_sizes()`, `uffd_register_with_ioctls()`/`uffd_unregister()`, procmap query helpers, `sys_mremap()`, KSM helpers, and hwpoison `unpoison_memory()`.
- Dependencies/integration: central dependency for the MM selftests shown here; talks to `/proc/*`, `/sys/kernel/mm/*`, `PAGEMAP_SCAN`, `PROCMAP_QUERY`, `UFFDIO_REGISTER`, and several debug/sysfs interfaces.
- Risks/study notes: many helpers exit the test immediately on unexpected kernel/userspace mismatches; `page_entry_is()` cross-checks pagemap reads against `PAGEMAP_SCAN` categories when available, which makes this file both a helper layer and a consistency checker.

## `sources/bpf-next/tools/testing/selftests/mm/vm_util.h`
- Purpose: header companion to `vm_util.c`, exposing pagemap bit definitions, lightweight page-size helpers, procmap wrapper types, and declarations used throughout MM selftests.
- Important symbols/config: pagemap bit macros (`PM_*`), kernel page-flag macros (`KPF_*`), `FORCE_READ`, cached `psize()`/`pshift()`, `struct procmap_fd`, inline logging helpers, `sz2ord()`, and the exported utility prototypes.
- Dependencies/integration: included by userfaultfd tests and other MM selftests; ties together `kselftest.h`, `<linux/fs.h>`, and direct VM/proc ABI constants.
- Risks/study notes: several inline helpers are intentionally header-only to match kselftest idioms; consumers depend on the bit definitions matching current kernel pagemap semantics, so this header is ABI-sensitive.

## `sources/bpf-next/tools/testing/selftests/mm/write_hugetlb_memory.sh`
- Purpose: thin shell wrapper for hugetlb charging/reservation tests that moves itself into a target memory cgroup and invokes `write_to_hugetlbfs`.
- Important symbols/config: positional args carry size, populate/write flags, cgroup, path, method, privacy, sleep, and reserve settings; uses `${cgroup_path:-/dev/cgroup/memory}` fallback when writing `cgroup.procs`.
- Dependencies/integration: front-end for `write_to_hugetlbfs.c`; intended to be called by a higher-level test harness with pre-created cgroups and hugetlbfs paths.
- Risks/study notes: no argument validation beyond passing values through; `set +e` means the wrapped binary’s exit status propagates without the script aborting earlier.

## `sources/bpf-next/tools/testing/selftests/mm/write_to_hugetlbfs.c`
- Purpose: helper binary that allocates hugetlb memory through three mechanisms (`hugetlbfs` file, anonymous `MAP_HUGETLB`, SysV SHM) with optional populate/write/sleep/private/noreserve variations.
- Important symbols/config: `enum method` selects backend; `sig_handler()` cleans up SysV SHM on `SIGINT`; CLI flags `-p`, `-s`, `-m`, `-o`, `-w`, `-l`, `-r`, `-n` map directly to test dimensions; `main()` performs allocation and optional write/hold behavior.
- Dependencies/integration: used by the wrapper shell script and likely hugetlb reservation/charging tests outside this prompt; depends on `mmap`, `shmget/shmat/shmdt`, hugetlbfs paths, and MAP/SHM hugetlb flags.
- Risks/study notes: only the SHM path has explicit signal-time cleanup; HUGETLBFS mode leaves file lifecycle to the caller; method selection is strict and exits on invalid inputs.

## `sources/bpf-next/tools/testing/selftests/module/Makefile`
- Purpose: kselftest build manifest for the `module` subset.
- Important symbols/config: `TEST_PROGS := find_symbol.sh`; empty `all` target prevents bare `make` from running tests; includes `../lib.mk` for standard selftest wiring.
- Dependencies/integration: integrates the shell test into the generic selftests framework.
- Risks/study notes: no compiled artifacts or clean logic here; behavior is almost entirely delegated to `lib.mk` and the script.

## `sources/bpf-next/tools/testing/selftests/module/find_symbol.sh`
- Purpose: stress script for module symbol lookup behavior via repeated `modprobe` patterns around `test_kallsyms_*` modules.
- Important symbols/config: `test_reqs()` enforces `modprobe`, `kmod`, `perf`, and root; `load_mod()` measures module load time with `perf stat` on `x86_64` and falls back to `time` elsewhere; `remove_all()` unloads the test modules.
- Dependencies/integration: depends on module test artifacts named `test_kallsyms_[a-d]`, `/proc/sys/kernel/modprobe`, and kmod tooling.
- Risks/study notes: non-`x86_64` path exits `1` after `time`, so only x86_64 appears to be intended as a real pass path; the script assumes module names exist and can be loaded/unloaded in the current kernel build.

## `sources/bpf-next/tools/testing/selftests/mount/Makefile`
- Purpose: build/run manifest for basic mount selftests.
- Important symbols/config: `CFLAGS = -Wall -O2`; `TEST_PROGS := run_unprivileged_remount.sh run_nosymfollow.sh`; `TEST_GEN_FILES := unprivileged-remount-test nosymfollow-test`; includes `../lib.mk`.
- Dependencies/integration: compiles the two C binaries and exposes the wrapper scripts to the kselftest runner.
- Risks/study notes: simple makefile, but the split between `TEST_PROGS` and `TEST_GEN_FILES` matters because the scripts are the top-level test entry points.

## `sources/bpf-next/tools/testing/selftests/mount/nosymfollow-test.c`
- Purpose: validates remounting a filesystem with `MS_NOSYMFOLLOW` by checking symlink traversal, `readlink`, `realpath`, and `statfs` flag reporting inside new user/mount namespaces.
- Important symbols/config: `create_and_enter_ns()` creates a user namespace, maps caller IDs to root, then unshares mount namespace; `setup_symlink()`, `test_link_traversal()`, `test_readlink()`, `test_realpath()`, and `test_statfs()` form the assertions.
- Dependencies/integration: invoked by `run_nosymfollow.sh`; depends on namespace creation, tmpfs/ramfs mounting on `/tmp`, and `MS_NOSYMFOLLOW` / `ST_NOSYMFOLLOW` availability.
- Risks/study notes: this test uses hard-coded `/tmp/data` and `/tmp/symlink` paths in a private mount namespace; `open(LINK, 0, O_RDWR)` passes an odd argument pattern, but with flags `0` it effectively tests plain traversal behavior.

## `sources/bpf-next/tools/testing/selftests/mount/run_nosymfollow.sh`
- Purpose: trivial wrapper that executes `./nosymfollow-test`.
- Important symbols/config: no option handling or skip logic.
- Dependencies/integration: intended for kselftest’s script-driven execution model.
- Risks/study notes: all environment validation is delegated to the compiled binary.

## `sources/bpf-next/tools/testing/selftests/mount/run_unprivileged_remount.sh`
- Purpose: wrapper that runs `./unprivileged-remount-test` only when user namespace mapping support is present.
- Important symbols/config: `ksft_skip=4`; checks for `/proc/self/uid_map` and emits a warning/skip otherwise.
- Dependencies/integration: fronts the compiled remount test for kselftest.
- Risks/study notes: this is a capability probe only; deeper failures are left to the C test.

## `sources/bpf-next/tools/testing/selftests/mount/unprivileged-remount-test.c`
- Purpose: tests which mount flags can be preserved or changed via unprivileged remounts inside nested user/mount namespaces, plus a bind-remount case for privileged mounts.
- Important symbols/config: namespace/file-writing helpers mirror the nosymfollow test; `read_mnt_flags()` maps `statvfs` flags back to `MS_*`; `test_unpriv_remount()` is the core child-process scenario; `main()` enumerates readonly, nosuid, noexec, and atime-mode combinations.
- Dependencies/integration: built/run by the mount selftests makefile and wrapper script; relies on `ramfs`, `devpts`, bind mounts, `statvfs`, and user namespace privilege transitions.
- Risks/study notes: every check is fail-fast via `die()`, so the first unexpected remount behavior aborts the whole program; the test assumes `/tmp` and `/dev` are usable mount targets/sources in the current environment.

## `sources/bpf-next/tools/testing/selftests/mount_setattr/Makefile`
- Purpose: build manifest for the `mount_setattr` selftest harness.
- Important symbols/config: `CFLAGS = -g $(KHDR_INCLUDES) -Wall -O2 -pthread`; `LOCAL_HDRS += ../filesystems/wrappers.h`; `TEST_GEN_PROGS := mount_setattr_test`; includes `../lib.mk`.
- Dependencies/integration: ensures the generated test is compiled with pthreads and kernel-header include paths.
- Risks/study notes: dependency on `wrappers.h` signals the test uses raw fs/mount syscalls beyond libc wrappers.

## `sources/bpf-next/tools/testing/selftests/mount_setattr/mount_setattr_test.c`
- Purpose: comprehensive selftest harness for `mount_setattr()`, `open_tree()`, detached mount trees, mount propagation, idmapped mounts, `MOUNT_ATTR_NOSYMFOLLOW`, and related namespace restrictions.
- Important symbols/config: raw syscall shims `sys_mount_setattr()` and `sys_open_tree_attr()`; namespace helpers `create_and_enter_userns()`/`prepare_unpriv_mountns()`; fixtures `mount_setattr` and `mount_setattr_idmapped`; many `TEST_F` cases validate attribute semantics, recursive behavior, open-tree attach/move rules, multi-threaded use, and idmap restrictions.
- Dependencies/integration: uses `kselftest_harness.h`, `../filesystems/wrappers.h`, raw mount syscalls, `statx`, `move_mount`, `open_tree`, `fsopen/fsconfig/fsmount`, namespace syscalls, and an ext4 loopback image created via external `mkfs.ext4`/`mount`.
- Risks/study notes: this file is heavily ABI-focused and encodes subtle kernel invariants around anonymous mount namespaces and detached trees; it mutates `/mnt` and `/tmp` layouts extensively inside private namespaces, and several tests depend on support for newer syscalls or skip when unavailable.

## `sources/bpf-next/tools/testing/selftests/move_mount_set_group/Makefile`
- Purpose: build manifest for the `move_mount(MOVE_MOUNT_SET_GROUP)` selftest.
- Important symbols/config: `CFLAGS = -g $(KHDR_INCLUDES) -Wall -O2`; `TEST_GEN_FILES += move_mount_set_group_test`; includes `../lib.mk`.
- Dependencies/integration: standard selftest build hookup.
- Risks/study notes: no standalone logic beyond build registration.

## `sources/bpf-next/tools/testing/selftests/move_mount_set_group/move_mount_set_group_test.c`
- Purpose: validates `move_mount()` with `MOVE_MOUNT_SET_GROUP`, especially propagation-group semantics across nested user/mount namespaces.
- Important symbols/config: namespace helpers reused from mount_setattr patterns; `move_mount_set_group_supported()` feature-probes by constructing a shared bind setup; fixture `move_mount_set_group`; `get_nestedns_mount_cb()` captures userns/mntns/mount fds from cloned children; `complex_sharing_copying` checks that moving a mount with set-group semantics yields a shared mount in the target namespace.
- Dependencies/integration: uses `kselftest_harness.h`, raw `__NR_move_mount`, `setns`, cloned helper processes, and tmpfs mounts under `/tmp`.
- Risks/study notes: support detection itself mutates `/tmp` and returns a tri-state (`-1` error, `0` unsupported, `1` supported); correctness depends on cross-namespace fd handoff via `CLONE_VFORK | CLONE_VM | CLONE_FILES`.

## `sources/bpf-next/tools/testing/selftests/mqueue/Makefile`
- Purpose: build manifest for POSIX message queue selftests.
- Important symbols/config: `CFLAGS += -O2`; `LDLIBS = -lrt -lpthread -lpopt`; `TEST_GEN_PROGS := mq_open_tests mq_perf_tests`; includes `../lib.mk`.
- Dependencies/integration: links against realtime, pthread, and popt libraries required by the two binaries.
- Risks/study notes: external `popt` dependency is build-relevant; no runtime logic here.

## `sources/bpf-next/tools/testing/selftests/mqueue/mq_open_tests.c`
- Purpose: functional test for `mq_open()` behavior under varying system-wide queue defaults/maxima and `RLIMIT_MSGQUEUE`, including privileged vs unprivileged effective UID cases.
- Important symbols/config: proc knobs `msg_default`, `msgsize_default`, `msg_max`, `msgsize_max`; lifecycle helpers `shutdown()`, `get()/set()`, `getr()/setr()`, `validate_current_settings()`; `test_queue()` and `test_queue_fail()` probe expected success/failure modes.
- Dependencies/integration: depends on root privileges, writable `/proc/sys/fs/mqueue/*`, `mq_*` APIs, `RLIMIT_MSGQUEUE`, and kselftest skip support.
- Risks/study notes: the program rewrites global kernel mqueue settings and restores them on shutdown; the assertions intentionally probe kernel policy details like default-vs-max coupling and 2GB total-size rejection, so this is both a correctness and compatibility test.

## `sources/bpf-next/tools/testing/selftests/mqueue/mq_perf_tests.c`
- Purpose: performance-oriented mqueue benchmark/stress tool with two modes: one-shot benchmarking and continuous cache-thrashing workloads pinned to chosen CPUs.
- Important symbols/config: CLI via `popt`; global tuning of `msg_max`, `msgsize_max`, `RLIMIT_MSGQUEUE`, and `nice`; signal-driven cleanup in `shutdown()` plus `SIGUSR1` worker termination; worker threads `fake_cont_thread()`, `cont_thread()`, and `perf_test_thread()`; macros `do_send_recv()` and `drain_queue()` implement tight benchmark loops.
- Dependencies/integration: built as a selftest binary but behaves like a benchmark harness; depends on root, POSIX mqueues, pthread affinity APIs, popt, and realtime library support.
- Risks/study notes: it deliberately raises limits to extremes (`RLIM_INFINITY`, maximum writable proc values) and pins threads to CPUs, so it is intrusive by design; continuous mode is intended for interference experiments rather than pass/fail regression testing.

## `sources/bpf-next/tools/testing/selftests/mseal_system_mappings/Makefile`
- Purpose: build manifest for the `sysmap_is_sealed` selftest binary.
- Important symbols/config: `CFLAGS += -std=c99 -pthread -Wall $(KHDR_INCLUDES)` and `TEST_GEN_PROGS := sysmap_is_sealed`; includes `../lib.mk`.
- Dependencies/integration: registers one generated program with the selftests framework.
- Risks/study notes: only build metadata is visible here, so behavior of the actual test cannot be assessed from this work item.
