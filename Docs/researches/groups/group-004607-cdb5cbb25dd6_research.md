## `sources/bpf-next/tools/testing/selftests/bpf/xskxceiver.c`
- Purpose: top-level AF_XDP selftest runner for packet-path validation across SKB, DRV, and zerocopy modes. It sets up two interfaces/sockets, selects tests, probes platform capability, and reports via `kselftest`.
- Important symbols: `ifobj_zc_avail()` probes XDP_ZEROCOPY by creating UMEM/socket state; `parse_command_line()` fills `ifobject` state and global options; `is_xdp_supported()` loads a minimal XDP program and attaches it in DRV mode as a feature probe; `run_pkt_test()` normalizes PASS/SKIP/FAIL handling.
- Dependencies: heavy reliance on helpers and data defined elsewhere: `ifobject_*`, `xsk_configure_*`, `tests`, `ci_skip_tests`, `test_init()`, `pkt_stream_*`, `worker_testapp_validate_*`, `read_procfs_val()`, `init_iface()`, and the generated skeleton `xsk_xdp_progs.skel.h`.
- Integration role: orchestrator only. It computes environment-dependent values like `umem_tailroom`, initializes both interfaces, expands plan counts for `ksft_set_plan()`, and iterates test matrix by mode and selected test id.
- Risks: lots of capability probing is side-effectful and environment-sensitive; early `exit_with_error()` paths abort the whole binary; correctness depends on kernel support, interface setup, and external helper behavior not shown here.
- Study notes: this file is the control plane. The actual packet semantics live in the test callbacks and XSK helper layer, while this code mostly handles feature gating, test scheduling, and cleanup.

## `sources/bpf-next/tools/testing/selftests/bpf/xskxceiver.h`
- Purpose: local constants and compatibility shims for the XSK selftest.
- Important symbols: fallback definitions for `SOL_XDP`, `AF_XDP`, `PF_XDP`; test constants like `MAX_TEARDOWN_ITER`, `MAX_ETH_JUMBO_SIZE`, `RUN_ALL_TESTS`, `XSK_UMEM__INVALID_FRAME_SIZE`.
- Dependencies: includes the XDP skeleton header and common XSK header, so it participates in the AF_XDP/XDP build boundary.
- Integration role: shared constant surface for `xskxceiver.c` and likely companion test/helper code.
- Risks: compatibility defines can hide header/version skew; constants such as jumbo/frame limits are assumptions shared across tests.
- Study notes: useful as the quickest map of what cases the XSK tests care about: teardown loops, jumbo/multibuffer limits, invalid frame sizing.

## `sources/bpf-next/tools/testing/selftests/breakpoints/Makefile`
- Purpose: arch-gated build manifest for breakpoint selftests.
- Important symbols: normalizes `ARCH` to x86/aarch64 buckets; always builds `step_after_suspend_test`; conditionally adds `breakpoint_test` or `breakpoint_test_arm64`.
- Dependencies: inherits common selftest build behavior from `../lib.mk`.
- Integration role: keeps arch-specific ptrace/debug-register tests out of unsupported builds.
- Risks: arch normalization is simple string rewriting; unusual arch names may miss the intended target.
- Study notes: this directory is explicitly split by hardware breakpoint ABI differences rather than hiding them behind `#ifdef`s in one file.

## `sources/bpf-next/tools/testing/selftests/breakpoints/breakpoint_test.c`
- Purpose: x86 ptrace selftest for instruction breakpoints, watchpoints, and trap handling in the `do_debug()` path.
- Important symbols: `set_breakpoint_addr()` and `toggle_breakpoint()` directly manipulate debug registers through `PTRACE_POKEUSER`; `trigger_tests()` is the traced child’s access generator; `check_success()` synchronizes parent/child progress through the shared `nr_tests` and `trapped` globals.
- Dependencies: x86 `struct user.u_debugreg[]` layout, `ptrace`, signals, and `kselftest`.
- Integration role: validates kernel delivery of SIGTRAP for local/global execution breakpoints, write/read-write watchpoints, `icebp`, and `int3`.
- Risks: very architecture- and ABI-specific; uses parent/child shared address assumptions under fork/ptrace; weak error recovery in some ptrace failure paths (`exit(-1)`).
- Study notes: the `nr_tests` counter is the key synchronization device preventing false positives when parent and child get out of step.

## `sources/bpf-next/tools/testing/selftests/breakpoints/breakpoint_test_arm64.c`
- Purpose: arm64 hardware watchpoint selftest focused on byte-select behavior for different access sizes and offsets.
- Important symbols: `set_watchpoint()` programs `NT_ARM_HW_WATCH` via `PTRACE_SETREGSET`; `run_test()` forks a traced child, installs one watchpoint, resumes, and verifies `SIGTRAP` with `TRAP_HWBKPT`; `child()` performs aligned writes of sizes 1..32 bytes.
- Dependencies: arm64 ptrace regset ABI, `struct user_hwdebug_state`, `TRAP_HWBKPT`.
- Integration role: covers both matching and non-matching offset cases, including negative offsets, with a fixed test plan of 213 cases.
- Risks: hardware support varies; `errno == EIO` is treated as “not supported” but the code still prints a generic failure line afterward; timing relies on `alarm(3)` to catch hangs.
- Study notes: this file is about address-byte-mask correctness, not generic breakpoint coverage.

## `sources/bpf-next/tools/testing/selftests/breakpoints/step_after_suspend_test.c`
- Purpose: validates `PTRACE_SINGLESTEP` behavior after suspend/resume, per CPU.
- Important symbols: `run_test()` does the traced-child lifecycle and checks `SIGSTOP -> SINGLESTEP -> SIGTRAP -> CONT -> exit`; `suspend()` arms a `CLOCK_BOOTTIME_ALARM` timer, writes `"mem"` to `/sys/power/state`, and verifies `/sys/power/suspend_stats/success` increased.
- Dependencies: ptrace, CPU affinity APIs, timerfd alarm clocks, sysfs power management, root privileges for suspend.
- Integration role: regression test for debug state surviving suspend transitions; `-n` skips the actual suspend to isolate the ptrace path.
- Risks: highly environment-dependent, root-required, and interacts with system power state; failures may reflect platform policy rather than kernel ptrace bugs.
- Study notes: the per-CPU loop matters because debug/singlestep state can be CPU-local on some implementations.

## `sources/bpf-next/tools/testing/selftests/cachestat/Makefile`
- Purpose: build recipe for the cachestat syscall selftest.
- Important symbols: builds `test_cachestat`, adds kernel headers, `-Wall`, and links `-lrt`.
- Dependencies: `../lib.mk` and current kernel headers exposing `struct cachestat` ABI.
- Integration role: minimal wrapper around one generated test binary.
- Risks: assumes the userspace headers match the kernel providing `__NR_cachestat`.
- Study notes: the interesting logic is all in the C file; the Makefile just ensures syscall-facing headers are available.

## `sources/bpf-next/tools/testing/selftests/cachestat/test_cachestat.c`
- Purpose: syscall-level validation of `cachestat` across device files, regular files, shmem, mmap-backed writes, and `fsync`.
- Important symbols: `test_cachestat()` is the central syscall exerciser; `write_exactly()` fills files with random data; `run_cachestat_test()` covers shmem and mmap cases over a selected range; `print_cachestat()` logs the returned counters.
- Dependencies: `__NR_cachestat`, `struct cachestat`, `struct cachestat_range`, tmpfs detection via `statfs`, POSIX shm, mmap.
- Integration role: checks basic ABI/error handling (`EBADF`, `ENOSYS`) and coarse accounting invariants like `nr_cache + nr_evicted == num_pages`.
- Risks: tests accept broad invariants rather than exact per-counter values; temporary object cleanup is uneven (`run_cachestat_test()` unlinks shm unconditionally, even for the plain-file case).
- Study notes: the file is testing ABI survivability and high-level accounting consistency, not exact reclaim semantics.

## `sources/bpf-next/tools/testing/selftests/capabilities/Makefile`
- Purpose: build rules for execve/capability transition tests.
- Important symbols: `validate_cap` is produced as a file helper, `test_execve` as the main binary; links `libcap-ng`, `librt`, and `libdl`.
- Dependencies: kernel headers and `cap-ng`.
- Integration role: ensures the helper binary exists beside the main orchestrator so exec-based capability transitions can be observed.
- Risks: external library dependency (`cap-ng`) is mandatory.
- Study notes: the split between helper and driver is essential because capability state must be checked post-`execve()` in a fresh image.

## `sources/bpf-next/tools/testing/selftests/capabilities/test_execve.c`
- Purpose: end-to-end test of Linux capability propagation across namespaces, uid changes, ambient capabilities, and SUID/SGID exec.
- Important symbols: `create_and_enter_ns()` builds either a privileged mount namespace or a user+mount namespace and programs uid/gid maps; `fork_wait()` is the local test harness primitive; `exec_validate_cap()` / `exec_other_validate_cap()` delegate the post-exec assertion to `validate_cap`.
- Dependencies: `cap-ng`, `prctl(PR_CAP_AMBIENT, ...)`, user namespaces, mount namespaces, file ownership/mode changes, tmpfs mounting.
- Integration role: sets up controlled binaries (`validate_cap`, SUID/SGID copies) in a private tmpfs and then checks expected effective/permitted/inheritable/ambient bits under multiple identities.
- Risks: privilege model is complex and environment-sensitive; many tests are skipped without outer privilege; file-copy helper `copy_fromat_to()` assumes tmpfs/no short writes; correctness depends on helper binary presence.
- Study notes: this is primarily a capability transition matrix encoded procedurally; the comments like `Root +ia, suidnonroot => ip` are the most important study anchors.

## `sources/bpf-next/tools/testing/selftests/capabilities/validate_cap.c`
- Purpose: tiny post-`execve()` checker for one capability (`CAP_NET_BIND_SERVICE`) across effective, permitted, inheritable, and ambient sets.
- Important symbols: `bool_arg()` parses expected boolean argv values; main compares live capability state via `capng_have_capability()` and `prctl(PR_CAP_AMBIENT_IS_SET, ...)`; optional `AT_SECURE` reporting is included through `getauxval`.
- Dependencies: `cap-ng`, `prctl`, glibc `getauxval` availability.
- Integration role: trusted assertion endpoint used by `test_execve.c` after each capability-transition scenario.
- Risks: checks only one capability, so it validates propagation rules rather than full-set integrity.
- Study notes: deliberately minimal helper; if this binary is wrong, the whole capability suite gives misleading results.

## `sources/bpf-next/tools/testing/selftests/cgroup/Makefile`
- Purpose: build and test manifest for the cgroup selftest suite plus shared library wiring.
- Important symbols: enumerates shell tests, generated helpers, and C binaries; includes `lib/libcgroup.mk` so most binaries link against shared cgroup utility objects.
- Dependencies: `../lib.mk`, `lib/libcgroup.mk`, local headers from `clone3` and `pidfd`.
- Integration role: central aggregator for v2 core/controller tests and a few v1 shell scripts.
- Risks: many tests are root- and environment-dependent; omission from `TEST_GEN_PROGS` means a source file is not exercised by default.
- Study notes: this directory is organized around controller families, with `libcgroup` providing the reusable execution and file helpers.

## `sources/bpf-next/tools/testing/selftests/cgroup/lib/cgroup_util.c`
- Purpose: shared support library for cgroup selftests: path construction, file I/O, cgroup creation/destruction, process migration, clone3 helpers, procfs reads, and inotify waiting.
- Important symbols: `cg_read()/cg_write()` wrap control files; `cg_find_root()` parses `/proc/self/mounts` to locate cgroup v1/v2 roots; `cg_run()` and `cg_run_nowait()` place work into cgroups; `clone_into_cgroup()` exposes `CLONE_INTO_CGROUP`; `cg_killall()` and `cg_destroy()` handle teardown; `cg_prepare_for_wait()` / `memcg_prepare_for_wait()` build inotify waits.
- Dependencies: generic UNIX syscalls plus clone3 selftest headers; behavior depends on `cg_test_v1_named` for thread-file and `/proc/*/cgroup` formatting.
- Integration role: this is the substrate almost every cgroup test uses, which keeps controller-specific files small and mostly declarative.
- Risks: some helpers leak allocations (`cg_control()` result passed directly into `inotify_add_watch()`); mount parsing is simplistic tokenization; many interfaces return `-errno` or plain `-1` inconsistently.
- Study notes: understanding this file first makes the controller tests much easier, because most “interesting” actions are one-line wrappers around these helpers.

## `sources/bpf-next/tools/testing/selftests/cgroup/lib/include/cgroup_util.h`
- Purpose: public header for the cgroup test utility layer.
- Important symbols: path-format macros (`CG_THREADS_FILE`, `CG_PATH_FORMAT`), tolerance helpers `values_close()` / `values_close_report()`, and the exported API for cgroup/process/procfs operations.
- Dependencies: couples callers to the global `cg_test_v1_named` mode.
- Integration role: shared contract between the library and all cgroup tests.
- Risks: mode-dependent macros mean behavior can silently differ between v1 named hierarchy fallback and v2.
- Study notes: `values_close_report()` is widely used in resource-accounting tests to tolerate noisy counters while still printing useful failure diagnostics.

## `sources/bpf-next/tools/testing/selftests/cgroup/lib/libcgroup.mk`
- Purpose: make fragment that compiles `lib/cgroup_util.c` once and links it into cgroup tests.
- Important symbols: `LIBCGROUP_C`, `LIBCGROUP_O`, include path injection for `lib/include`, and directory creation for object output.
- Dependencies: `$(selfdir)`/`$(OUTPUT)` conventions from the selftests build system.
- Integration role: avoids duplicating utility code across many controller test binaries.
- Risks: only one source file is included; any future utility split would need this manifest updated.
- Study notes: build glue is thin but important, because most cgroup tests assume `cgroup_util.h` and the shared object are available.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_core.c`
- Purpose: broad cgroup-core semantics test suite covering topology rules, migration, populated state, clone-into-cgroup, destroy races, and permission checks.
- Important symbols: individual `test_cgcore_*` functions encode distinct kernel invariants; `setup_named_v1_root()` provides fallback coverage on named v1 hierarchies when v2 is unavailable; the `tests[]` table drives `ksft` reporting.
- Dependencies: the entire `cgroup_util` layer, pthreads for thread migration tests, `clone()`/`clone3()` helpers, mount APIs for v1 fallback.
- Integration role: core behavioral regression suite independent of any one controller, though many cases are v2-only and skip under `cg_test_v1_named`.
- Risks: some tests intentionally depend on precise errno contracts like `EOPNOTSUPP`, `EACCES`, `ENOENT`; permission tests mutate euid and cgroup namespace state and are fragile on restricted systems.
- Study notes: the strongest conceptual groups are topology (`threaded/domain`), migration (`proc` vs thread), and authority-at-open-time tests.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpu.c`
- Purpose: cgroup v2 CPU controller suite covering subtree visibility, `cpu.stat`, nice accounting, `cpu.weight`, nested weights, and `cpu.max`.
- Important symbols: `hog_cpus_timed()` is the core workload generator, with process-clock or wall-clock timing modes; `run_cpucg_weight_test()` and `run_cpucg_nested_weight_test()` encode proportional-share experiments; `values_close_report()` is used for tolerant validation.
- Dependencies: cgroup util library, pthreads, `get_nprocs()`, `cpu.stat`/`cpu.max` controller files.
- Integration role: controller-specific behavioral tests layered on generic cgroup process placement helpers.
- Risks: timing-based assertions can be noisy under system load or scheduler interference; several tests skip when CPU count is too low to realize the intended contention model.
- Study notes: the distinction between overprovisioned and underprovisioned scenarios is the key to understanding why equal-weight vs proportional-weight outcomes differ.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset.c`
- Purpose: focused permission tests for cpuset migrations and controller toggling on cgroup v2.
- Important symbols: `test_cpuset_perms_object()` checks whether process migration authority depends on parent path permissions rather than the migrated task; `test_cpuset_perms_subtree()` checks controller enable/disable transitions from an unprivileged delegated subtree.
- Dependencies: cpuset controller enabled in v2, cgroup util helpers, uid changes to `TEST_UID`.
- Integration role: narrower than the large shell cpuset matrix; this binary concentrates on permission semantics.
- Risks: deliberately avoids configuring child `cpuset.cpus`, so it isolates permission behavior but not placement semantics; requires privilege to chown cgroup files before dropping uid.
- Study notes: the helper-child model is important here because the parent process stays privileged for cleanup while the action itself is performed unprivileged.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_prs.sh`
- Purpose: exhaustive shell-driven matrix test for cpuset v2 partition root state, effective CPU masks, remote partitions, hotplug interactions, isolated CPUs, and inotify on partition invalidation.
- Important symbols: giant `TEST_MATRIX` and `REMOTE_TEST_MATRIX` encode state transitions compactly; `set_ctrl_state()` interprets symbolic commands like `C`, `P`, `X`, `O`, `T`; `check_effective_cpus()`, `check_cgroup_states()`, and `check_isolcpus()` validate outcomes; `run_state_test()` and `run_remote_state_test()` execute the matrices.
- Dependencies: root, writable cpuset v2 hierarchy, CPU hotplug sysfs, optional debugfs scheduler data, generated helper `wait_inotify`, and at least 8 CPUs.
- Integration role: the most comprehensive cpuset-partition regression driver in this subset, complementing the smaller C tests.
- Risks: very environment-sensitive and timing-sensitive; uses sleeps and retries to wait for propagation; hotplug operations can disturb the host; correctness depends on textual mini-language parsing staying aligned with the test matrices.
- Study notes: treat this as a domain-specific state machine tester. The matrix notation is the main artifact, not the shell mechanics.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_v1_base.sh`
- Purpose: basic read/write smoke test for cpuset v1 control files.
- Important symbols: `ITF_MATRIX` lists interfaces, test values, and whether writes must happen at the root cpuset; `write_test()` performs write-back verification.
- Dependencies: root and an existing cpuset v1 mount.
- Integration role: legacy v1 coverage for plain interface mutability rather than semantics.
- Risks: assumes the tested values are valid on the host topology; no cleanup of modified root-only controls beyond overwriting during the sequence.
- Study notes: useful mainly as a compatibility smoke test when v1 is still deployed.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_v1_hp.sh`
- Purpose: v1 hotplug regression test for forced task migration when a cpuset loses all CPUs.
- Important symbols: creates a child cpuset, binds a sleeping task, offlines `cpu1`, and asserts the task’s `/proc/$pid/cpuset` moves back to `/`.
- Dependencies: root, cpuset v1 mount, CPU1 being hotpluggable.
- Integration role: legacy v1 edge-case coverage for CPU hotplug behavior.
- Risks: directly offlines/online CPUs on the host; hardcodes CPU1 and mem node 0; can misbehave on systems without that topology.
- Study notes: short but high-impact test because it mutates global CPU online state.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_freezer.c`
- Purpose: cgroup v2 freezer test suite covering basic freeze/unfreeze, tree semantics, migration, ptrace/stopped/vfork interactions, and `frozen_usec` accounting.
- Important symbols: `cg_freeze_wait()` and `cg_enter_and_wait_for_frozen()` wrap inotify plus state validation; `cg_check_freezetime()` reads `cgroup.stat.local`; the `test_cgfreezer_time_*` family checks accounting invariants across empty, populated, nested, migrated, parent, and child cases.
- Dependencies: freezer files (`cgroup.freeze`, `cgroup.events`, `cgroup.stat.local`), ptrace for traced-state tests, cgroup util helpers.
- Integration role: combines functional state-machine validation and time-accounting ABI checks for freezer.
- Risks: freeze-time checks are timing-based and use small sleeps, so heavily loaded systems may be noisy; some semantics rely on traced/stopped task states that are easy to perturb.
- Study notes: the suite is split between operational semantics and accounting semantics; understanding that split makes the file much easier to navigate.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_hugetlb_memcg.c`
- Purpose: validates hugetlb accounting against `memory.current` when `memory_hugetlb_accounting` is enabled.
- Important symbols: `get_hugepage_size()` gates the test to 2MB hugepages; `hugetlb_test_program()` allocates a hugetlb mapping, touches pages incrementally, and checks `memory.current` after reserve, first fault, full write, and unmap.
- Dependencies: cgroup v2 memory controller, hugetlb support, `/proc/sys/vm/nr_hugepages`, `MAP_HUGETLB`, and the `memory_hugetlb_accounting` mount option.
- Integration role: targeted controller/accounting regression, not a general hugetlb API test.
- Risks: mutates global `nr_hugepages`; assumes 2MB hugepages and approximate accounting within a 5% tolerance.
- Study notes: the key semantic being tested is “reservation should not charge, actual fault/use should.”

## `sources/bpf-next/tools/testing/selftests/cgroup/test_kill.c`
- Purpose: tests `cgroup.kill` on simple, hierarchical, and forkbomb populations.
- Important symbols: `cg_kill_wait()` writes `cgroup.kill` and waits on `cgroup.events`; `child_fn()` and `forkbomb_fn()` generate stable and explosive process populations; each `test_cgkill_*` case verifies eventual `populated 0`.
- Dependencies: cgroup util helpers plus pid waiting helper from `pidfd.h`.
- Integration role: regression coverage for cgroup-wide kill semantics and notification behavior.
- Risks: forkbomb case is intentionally aggressive; success depends on correct event propagation and cleanup of all descendants.
- Study notes: conceptually this is the `cgroup.kill` counterpart to freezer tests: same population patterns, but terminal teardown rather than suspend semantics.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_kmem.c`
- Purpose: memory-controller kernel-memory accounting tests for slab, dying memcgs, kernel stacks, percpu charges, and `/proc/kpagecgroup`.
- Important symbols: `alloc_dcache()` generates negative dentries; `test_kmem_basic()` validates slab reclaim under `memory.high`; `test_kmem_memcg_deletion()` checks aggregate accounting after many sub-cgroup deletions; `test_kmem_dead_cgroups()` polls `nr_dying_descendants`; `test_percpu_basic()` checks `memory.current` vs `memory.stat:percpu`.
- Dependencies: memory controller in v2, `pthread` for thread-heavy stack accounting, global procfs files.
- Integration role: validates kernel-memory-specific slices of memcg behavior that ordinary anon/file tests would miss.
- Risks: uses approximate accounting with a large tolerance derived from batching; some workloads are expensive (`1000` threads, many child cgroups).
- Study notes: this file is best read as “special memory buckets” coverage: slab, kernel stack, percpu, and dead-memcg cleanup.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_memcontrol.c`
- Purpose: main cgroup v2 memory-controller suite covering subtree exposure, current/peak accounting, min/low protection, high/max throttling, reclaim, swap limits, socket accounting, OOM events/group kill, and inotify deletion.
- Important symbols: `alloc_anon*` and `alloc_pagecache*` helpers create controlled workloads; `test_memcg_current_peak()` exercises per-FD `memory.peak` reset semantics; `test_memcg_protection()` models `memory.min`/`memory.low`; `reclaim_until()` validates `memory.reclaim`; `test_memcg_swap_max_peak()` covers `memory.swap.peak`; `test_memcg_sock()` checks socket charge visibility; OOM-group tests exercise `memory.oom.group`.
- Dependencies: cgroup util helpers, tmpfile support, sockets/network stack, swap availability for some tests, inotify, mount options `memory_recursiveprot` and `memory_localevents`.
- Integration role: broadest controller-specific suite in this subset; many later memory-controller changes would likely be validated here.
- Risks: wide environmental surface area and asynchronous stats; some tests rely on kernel timing/flush behavior and use retries; peak-reset semantics are FD-local and easy to misunderstand.
- Study notes: the file groups naturally into accounting (`current/peak/swap peak`), protection (`min/low/high/max/reclaim`), and failure/notification (`oom`, inotify, socket charge propagation) themes.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_pids.c`
- Purpose: validates `pids.max` enforcement and `pids.events` accounting.
- Important symbols: `test_pids_max()` confirms a second child creation fails with `EAGAIN` when the limit is hit; `test_pids_events()` checks that when `pids_localevents` is enabled, the `max` event is counted on the cgroup holding the limit rather than the child that failed.
- Dependencies: pids controller on cgroup v2 plus optional `pids_localevents` feature exposure.
- Integration role: narrow controller-specific ABI regression.
- Risks: semantics depend on the kernel feature flag; the test temporarily moves the current process into the limited cgroup and must restore it.
- Study notes: this is a good example of the suite distinguishing resource limit enforcement from event-accounting location.

## `sources/bpf-next/tools/testing/selftests/cgroup/test_stress.sh`
- Purpose: convenience wrapper to run `test_core` under `with_stress.sh` with subsystem and fork stressors enabled.
- Important symbols: invokes `./with_stress.sh -s subsys -s fork ${OUTPUT:-.}/test_core`.
- Dependencies: companion script `with_stress.sh`, built `test_core`, and whatever stress infrastructure that wrapper expects.
- Integration role: exercises core cgroup tests under added system stress to expose races that may not trigger in the normal path.
- Risks: behavior depends almost entirely on the external wrapper script, which is not shown here.
- Study notes: this file is just an execution mode selector; the real stress logic lives outside the visible prompt.
