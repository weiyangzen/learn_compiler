## `sources/bpf-next/tools/testing/selftests/rtc/rtctest.c`
Purpose: kselftest harness for Linux RTC devices, covering time reads, update interrupts, and both legacy alarm (`RTC_ALM_*`) and wake-alarm (`RTC_WKALM_*`) ioctls against `/dev/rtc0` or a CLI-supplied device. Key symbols: `FIXTURE(rtc)` with `fd`, `get_rtc_alarm_state()`, `rtc_time_to_timestamp()`, `nanosleep_with_retries()`, and multiple `TEST_F[_TIMEOUT]` cases; configuration constants bound loop duration and alarm deltas. Dependencies/integration: relies on `<linux/rtc.h>`, `kselftest_harness.h`, blocking `read()/select()/ioctl()` behavior, and skips on missing device or unsupported features. Risks/study notes: wall-clock timing makes minute/alarm tests inherently slow and somewhat environment-sensitive; `mktime()/timegm()` conversions assume sane RTC values and the tests intentionally distinguish “unsupported feature” from “kernel regression” via `RTC_PARAM_GET`.

## `sources/bpf-next/tools/testing/selftests/run_kselftest.sh`
Purpose: top-level installed-selftests runner that filters `collection:test` entries, delegates execution to `kselftest/runner.sh`, and emits KTAP plan/totals. Key configuration: `kselftest-list.txt` drives available tests; flags support summaries, per-test logs, dry-run, netns, timeout override, collection/test inclusion, and skip lists. Dependencies/integration: shells out to `run_many`, uses `grep/sed/cut/sort/uniq/wc`, optionally logs to `/dev/kmsg`, and returns `KSFT_FAIL` only when failures exist and `ERROR_ON_FAIL=true`. Risks/study notes: filtering is regex/word-splitting driven, so odd test names could behave badly; collection resolution and skip handling are plain text transforms, not structured parsing.

## `sources/bpf-next/tools/testing/selftests/rust/Makefile`
Purpose: declares the Rust selftest shell driver as a kselftest program. Key symbols/config: `TEST_PROGS += test_probe_samples.sh`; `include ../lib.mk` supplies install/run rules. Integration: this directory contributes only a script-level test, not compiled binaries. Study note: no Rust compilation happens here; it validates prebuilt sample modules.

## `sources/bpf-next/tools/testing/selftests/rust/test_probe_samples.sh`
Purpose: verifies that sample Rust kernel modules can be probed and removed. Key symbols/config: sources `ktap_helpers.sh`, tests `rust_minimal` and `rust_print`, uses `modprobe -n -q` for existence checks and `modprobe/-r` for load/unload. Dependencies/integration: depends on installed modules under `/lib/modules/$(uname -r)` and KTAP helper functions for result reporting. Risks/study notes: requires sufficient privilege and matching kernel/module installation; success only proves module insertion/removal, not functional behavior.

## `sources/bpf-next/tools/testing/selftests/safesetid/Makefile`
Purpose: builds and registers the SafeSetID selftest binary plus shell wrapper. Key config: `CFLAGS=-Wall -O2`, `LDLIBS=-lcap`, `TEST_GEN_FILES := safesetid-test`, `TEST_PROGS := safesetid-test.sh`. Integration: `lib.mk` handles compilation/installation. Study note: explicit `-lcap` reflects runtime capability manipulation in the C test.

## `sources/bpf-next/tools/testing/selftests/safesetid/safesetid-test.c`
Purpose: end-to-end SafeSetID LSM test that writes allowlist policies, mutates identities/capabilities, and validates `setuid/setgid/setgroups` plus user-namespace mapping restrictions. Important symbols: policy constants/UGIDs, `ensure_*_exists()`, `ensure_securityfs_mounted()`, `write_uid_policies()/write_gid_policies()`, `test_userns()`, `test_setuid()/test_setgid()/test_setgroups()`, `drop_caps()`. Dependencies/integration: requires root, `securityfs`, `CONFIG_SAFESETID`, libcap, writable `/sys/kernel/security/safesetid/*`, and it edits `/etc/passwd` and `/etc/group` to create synthetic identities. Risks/study notes: intentionally invasive and non-cleaning; it persists users/groups and policies, uses raw `clone(SYS_clone, CLONE_NEWUSER, NULL)`, and mixes capability retention with UID/GID transitions, so it is powerful but potentially brittle on constrained test systems.

## `sources/bpf-next/tools/testing/selftests/safesetid/safesetid-test.sh`
Purpose: minimal wrapper that enforces root execution and runs the compiled SafeSetID binary. Key config: kselftest skip code `4`, `check_root()` using `id -u`. Integration: shell layer provides kselftest-compatible skip semantics around the invasive binary. Study note: no cleanup or environment validation beyond root check; all substantive logic is in `safesetid-test`.

## `sources/bpf-next/tools/testing/selftests/sched/Makefile`
Purpose: builds the `cs_prctl_test` scheduler selftest. Key config: adds `-no-integrated-as` for clang, `CFLAGS += -O2 -Wall -g -I./ $(KHDR_INCLUDES) -Wl,-rpath=./`, `LDLIBS += -lpthread`, and declares both `TEST_GEN_FILES` and `TEST_PROGS`. Integration: standard `lib.mk` build, but explicitly links pthreads because the test clones threads/processes. Study note: `-Wl,-rpath=./` is unusual in selftests and suggests expected local runtime library resolution.

## `sources/bpf-next/tools/testing/selftests/sched/cs_prctl_test.c`
Purpose: exercises `prctl(PR_SCHED_CORE, ...)` core-scheduling cookie creation, sharing, and invalid-argument behavior across process, thread-group, and process-group scopes. Important symbols: fallback `gettid()`, local definitions for `PR_SCHED_CORE*`, `child_args`, `create_processes()/create_threads()`, `get_cs_cookie()`, `validate()`. Dependencies/integration: uses `clone()` heavily, pipe-based child TID handoff, and assumes core scheduling support; output is diagnostic rather than kselftest-harness based. Risks/study notes: one global `child_func_process_stack` is reused for every `clone()`ed process, which is notable; cleanup kills children on error, and the test doubles as a manual exploration tool via `-P/-T/-d/-k`.

## `sources/bpf-next/tools/testing/selftests/sched_ext/Makefile`
Purpose: custom build system for sched_ext selftests, generating BPF objects/skeletons, building a shared `runner`, and linking all testcase objects into one host-side binary. Key configuration: derives repo/tool paths, builds host `bpftool`, resolves `VMLINUX_BTF`, composes `BPF_CFLAGS`, creates `vmlinux.h`, generates `.bpf.skel.h` and `.subskel.h`, and enumerates `auto-test-targets`. Dependencies/integration: depends on libbpf, bpftool, Clang BPF backend, kernel BTF, sched_ext tool headers, and `lib.mk` with `OVERRIDE_TARGETS := 1`. Risks/study notes: highly toolchain-sensitive; the repeated `bpftool gen object` plus `diff` suggests link-idempotence validation, and only one host-wide scheduler can be active so all tests funnel through `runner`.

## `sources/bpf-next/tools/testing/selftests/sched_ext/allowed_cpus.bpf.c`
Purpose: struct_ops scheduler validating `scx_bpf_select_cpu_and()` and explicit allowed-CPU masking. Key symbols: global `allowed_cpumask` kptr, `validate_idle_cpu()`, `allowed_cpus_select_cpu`, `allowed_cpus_enqueue`, sleepable `allowed_cpus_init`, and syscall prog `select_cpu_from_user`. Dependencies/integration: uses `scx/common.bpf.h`, `bpf_cpumask_*`, UEI exit recording, and exports `allowed_cpus_ops` for userspace attachment. Risks/study notes: only first online CPU is allowed, so the test is intentionally restrictive; it checks both scheduler path and userspace-triggered helper behavior.

## `sources/bpf-next/tools/testing/selftests/sched_ext/allowed_cpus.c`
Purpose: userspace harness for the allowed-CPU scheduler test. Key symbols: `setup()` opens/loads skeleton, `test_select_cpu_from_user()` runs the syscall BPF prog via `bpf_prog_test_run_opts`, `run()` attaches struct_ops and checks `uei.kind == SCX_EXIT_NONE`. Dependencies/integration: depends on generated skeleton, libbpf, and `scx_test.h` macros; this test is registered into the shared `runner`. Risks/study notes: only lightly exercises runtime behavior by sleeping one second after attach; correctness is mostly enforced by BPF-side `scx_bpf_error()` checks.

## `sources/bpf-next/tools/testing/selftests/sched_ext/create_dsq.bpf.c`
Purpose: validates DSQ creation/destruction both globally during init and per-task during task lifecycle callbacks. Key symbols: `create_dsq_init_task`, `create_dsq_exit_task`, sleepable `create_dsq_init`, and `create_dsq_ops`. Dependencies/integration: uses `scx_bpf_create_dsq()`/`destroy_dsq()` and reports failure through `scx_bpf_error()`. Risks/study notes: `create_dsq_init()` returns `0` even after logging a DSQ creation failure in the loop, so the userspace test mainly detects catastrophic rather than fine-grained partial failures.

## `sources/bpf-next/tools/testing/selftests/sched_ext/create_dsq.c`
Purpose: harness that loads the DSQ-creation scheduler, attaches it, and treats successful attach/detach as pass. Dependencies/integration: generated skeleton plus `bpf_map__attach_struct_ops()`. Study notes: this is intentionally minimal because BPF-side helper failures are supposed to surface through scheduler attach/runtime behavior.

## `sources/bpf-next/tools/testing/selftests/sched_ext/cyclic_kick_wait.bpf.c`
Purpose: stress test for `SCX_KICK_WAIT` forward progress under a deliberate 3-CPU wait cycle. Key symbols: volatile CPU selectors `test_cpu_a/b/c`, counters `nr_enqueues`/`nr_wait_kicks`, `target_cpu()`, enqueue callback that rings A→B→C→A, and `timeout_ms = 1000U`. Dependencies/integration: relies on SCX kick semantics and UEI recording for watchdog exits. Risks/study notes: kthreads are special-cased to local/preempt inserts so test pressure comes from userspace workers only.

## `sources/bpf-next/tools/testing/selftests/sched_ext/cyclic_kick_wait.c`
Purpose: userspace side of the cyclic wait test; pins workers to three CPUs and ensures the scheduler survives 5 seconds of sustained enqueue traffic. Key symbols: `worker_ctx`, `worker_fn()` with `sched_yield()`, `join_worker()` with timed join, `run()` selecting first three allowed CPUs and wiring rodata. Dependencies/integration: pthreads, affinity APIs, generated skeleton, and UEI exit state. Risks/study notes: skips if fewer than three CPUs are available; failure is defined as scheduler exit, not detailed throughput validation.

## `sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_bogus_dsq_fail.bpf.c`
Purpose: verifies graceful failure when direct vtime dispatch from `ops.select_cpu()` targets a bogus DSQ ID. Key symbols: `ddsp_bogus_dsq_fail_select_cpu()` using `scx_bpf_dsq_insert_vtime(..., 0xcafef00d, ...)`, UEI exit recording. Integration: paired userspace test expects `SCX_EXIT_ERROR`. Study note: comment says fallback to built-in global DSQ is expected, so this probes error handling rather than successful scheduling.

## `sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_bogus_dsq_fail.c`
Purpose: harness for bogus-DSQ failure behavior. Key flow: open/load skeleton, attach, sleep one second, assert `uei.kind == EXIT_KIND(SCX_EXIT_ERROR)`. Risks/study notes: very small userspace logic; the real assertion surface is kernel-side scheduler ejection.

## `sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_vtimelocal_fail.bpf.c`
Purpose: verifies that vtime dispatching directly to built-in local DSQ from `ops.select_cpu()` is rejected. Key symbol: `ddsp_vtimelocal_fail_select_cpu()` calls `scx_bpf_dsq_insert_vtime(p, SCX_DSQ_LOCAL, ...)` after idle CPU pick. Integration: exit is recorded through UEI for userspace inspection. Study note: complementary to bogus-DSQ test, but here the invalidity is DSQ class, not DSQ existence.

## `sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_vtimelocal_fail.c`
Purpose: userspace harness asserting the above invalid vtime-local dispatch causes `SCX_EXIT_ERROR`. Dependencies/integration: standard sched_ext skeleton + `scx_test.h`. Study note: sleep-based wait assumes ejection is prompt.

## `sources/bpf-next/tools/testing/selftests/sched_ext/dequeue.bpf.c`
Purpose: comprehensive state-machine test for `ops.dequeue()` semantics across terminal DSQs, user DSQs, and a BPF-internal queue. Important symbols: `test_scenario`, task-storage `task_ctx_stor`, counters for enqueue/dequeue categories, queue map `global_queue`, and callbacks `dequeue_select_cpu/enqueue/dequeue/dispatch/init_task/init`. Dependencies/integration: uses task local storage, DSQ creation, explicit `SCX_OPS_ENQ_LAST`, and BPF-side invariant enforcement via `scx_bpf_error()`. Risks/study notes: this is one of the richer semantic tests; scenario 6 explicitly handles property-change dequeues racing with internal queue dispatch, which is where subtle scheduler bugs would surface.

## `sources/bpf-next/tools/testing/selftests/sched_ext/dequeue.c`
Purpose: drives all seven dequeue scenarios, forks workload processes, perturbs affinity to trigger `SCX_DEQ_SCHED_CHANGE`, and validates counter deltas. Key symbols: `worker_fn()`, `affinity_hammer_fn()`, `run_scenario()`, scenario-by-scenario `SCX_EQ/GT` assertions. Dependencies/integration: depends on BPF counters in `.bss`, pthread affinity hammer, and repeated attach/detach of the same scheduler. Risks/study notes: correctness depends on enough scheduling churn within short windows; the test documents expected semantics clearly and treats BPF-side state-machine failures as authoritative.

## `sources/bpf-next/tools/testing/selftests/sched_ext/dsp_local_on.bpf.c`
Purpose: validates dispatching to explicit per-CPU local DSQs from `ops.dispatch()`. Key symbols: queue map of PIDs, rodata `nr_cpus`, enqueue that buffers PIDs, dispatch that selects either a random CPU or current task CPU based on allowed CPUs/migration state. Dependencies/integration: `scx_bpf_dsq_insert(... SCX_DSQ_LOCAL_ON | target ...)`, task lookup by PID, UEI exit recording. Risks/study notes: random target selection intentionally broadens coverage, but only within fully-allowed, migration-enabled tasks.

## `sources/bpf-next/tools/testing/selftests/sched_ext/dsp_local_on.c`
Purpose: loads the scheduler, injects `nr_cpus = libbpf_num_possible_cpus()`, attaches for one second, and expects clean unregistration. Integration: thin userspace wrapper around the BPF-side DSQ-local-on behavior. Study note: no explicit workload generation is needed because normal system scheduling is enough.

## `sources/bpf-next/tools/testing/selftests/sched_ext/enq_last_no_enq_fails.bpf.c`
Purpose: negative configuration test for `SCX_OPS_ENQ_LAST` without an `ops.enqueue()` callback. Key symbols: `exit_kind` written in sleepable exit callback, `enq_last_no_enq_fails_ops.flags = SCX_OPS_ENQ_LAST`. Integration: the scheduler is expected to eject itself after attach. Study note: it tests validation of struct_ops contract rather than scheduling logic.

## `sources/bpf-next/tools/testing/selftests/sched_ext/enq_last_no_enq_fails.c`
Purpose: harness confirming attach succeeds but the scheduler immediately exits due to invalid configuration. Key checks: attached link must exist, `skel->bss->exit_kind` must become nonzero. Risks/study notes: the test distinguishes “attach-time rejection” from “accepted then ejected”.

## `sources/bpf-next/tools/testing/selftests/sched_ext/enq_select_cpu.bpf.c`
Purpose: validates `scx_bpf_select_cpu_dfl()` from both `ops.enqueue()` and a syscall BPF program. Key symbols: trivial `select_cpu` that bounces to enqueue, enqueue choosing local/global based on `found`, syscall prog `select_cpu_from_user`, UEI recording. Dependencies/integration: couples scheduler path and `bpf_prog_test_run_opts` path around the same CPU-picking helper. Study note: useful for checking helper availability across SCX and syscall program contexts.

## `sources/bpf-next/tools/testing/selftests/sched_ext/enq_select_cpu.c`
Purpose: userspace harness for the default CPU-selection helper test. Key flow: open/load, attach scheduler, invoke `select_cpu_from_user` via prog test run, sleep, assert `SCX_EXIT_NONE`. Risks/study notes: printed CPU is diagnostic only; pass/fail hinges on successful helper execution and no scheduler exit.

## `sources/bpf-next/tools/testing/selftests/sched_ext/exit.bpf.c`
Purpose: verifies clean `scx_bpf_exit()` from multiple callback sites. Important symbols: rodata `exit_point`, `EXIT_CLEANLY()` macro, DSQ `DSQ_ID`, and callbacks that conditionally exit from `select_cpu`, `enqueue`, `dispatch`, `enable`, `init_task`, or sleepable `init`. Dependencies/integration: shares enum values via `exit_test.h` and records UEI on exit. Study note: this probes many scheduler lifecycle points with the same skeleton, making it a good reference for allowable exit contexts.

## `sources/bpf-next/tools/testing/selftests/sched_ext/exit.c`
Purpose: iterates all exit cases, loading a fresh skeleton each time and checking that exit metadata matches the requested callback. Key symbols: loop over `enum exit_test_case`, single-CPU skip for `EXIT_SELECT_CPU`, wait loop on `uei.kind`, assertions on `uei.kind`, `exit_code`, and `uei.msg`. Dependencies/integration: relies on stringified numeric exit message from BPF side. Risks/study notes: good example of reusing one BPF program with different rodata to test multiple paths.

## `sources/bpf-next/tools/testing/selftests/sched_ext/exit_test.h`
Purpose: shared enum contract between BPF and userspace for exit-point selection. Key symbol: `enum exit_test_case` ordering from `EXIT_SELECT_CPU` through `EXIT_INIT`. Integration: ABI-like header because both sides depend on numeric enum stability. Study note: changing enum order changes test semantics.

## `sources/bpf-next/tools/testing/selftests/sched_ext/hotplug.bpf.c`
Purpose: tests scheduler behavior on CPU online/offline events, both with explicit callbacks and without them. Key symbols: `exit_from_hotplug()`, sleepable `hotplug_cpu_online/offline`, two struct_ops tables `hotplug_cb_ops` and `hotplug_nocb_ops`, and flags from `hotplug_test.h`. Dependencies/integration: uses `scx_bpf_create_dsq()` in hotplug path to prove blocking kfunc eligibility, then exits with restart reason codes. Study note: covers kernel-driven hotplug restart and BPF-managed restart.

## `sources/bpf-next/tools/testing/selftests/sched_ext/hotplug.c`
Purpose: toggles `/sys/devices/system/cpu/cpu1/online` to validate hotplug-triggered scheduler exits and attach races. Key symbols: `is_cpu_online()`, `toggle_online_status()`, `test_hotplug()`, `test_hotplug_attach()`. Dependencies/integration: depends on helper functions from `util.[ch]`, hotplug seq helpers in `scx/common.h`, writable sysfs CPU hotplug controls, and UEI codes. Risks/study notes: highly privileged and environment-sensitive; cleanup forces CPU1 back online, but failure paths could still leave temporary host state changes.

## `sources/bpf-next/tools/testing/selftests/sched_ext/hotplug_test.h`
Purpose: shared bit definitions for BPF/userspace interpretation of custom hotplug exit reasons. Key symbols: `HOTPLUG_EXIT_RSN`, `HOTPLUG_ONLINING`. Integration: small ABI header tied to `UEI_REPORT()` expectations. Study note: only low bits are custom; they are ORed with generic SCX exit codes.

## `sources/bpf-next/tools/testing/selftests/sched_ext/init_enable_count.bpf.c`
Purpose: counts how often `init_task`, `exit_task`, `enable`, and `disable` fire, and distinguishes fork-based from transition-based init paths. Key symbols: `init_task_cnt`, `exit_task_cnt`, `enable_cnt`, `disable_cnt`, `init_fork_cnt`, `init_transition_cnt`, and the corresponding callbacks. Integration: used by userspace to compare global vs partial-switch scheduler behavior. Study note: pure counter scheduler; no dispatch logic because it tests lifecycle callbacks only.

## `sources/bpf-next/tools/testing/selftests/sched_ext/init_enable_count.c`
Purpose: validates callback counts under global and partial switching by mixing pre-forked tasks, SCHED_EXT children, and SCHED_OTHER children. Important symbols: `run_test(bool global)`, `SCHED_EXT 7`, pipe-synchronized prefork burst, `SCX_OPS_SWITCH_PARTIAL` flag mutation. Dependencies/integration: relies on attach/detach side effects to transition many tasks into SCX and uses `sched_setscheduler()` from children. Risks/study notes: intentionally probabilistic claim that transition count should exceed fork count; comments acknowledge possible but unlikely flakiness from outside system activity.

## `sources/bpf-next/tools/testing/selftests/sched_ext/maximal.bpf.c`
Purpose: “everything defined” scheduler that exercises loadability of nearly the full `sched_ext_ops` surface. Key symbols: every callback stub, tracepoint prog `maximal_sched_switch`, cgroup hooks, `maximal_init()` creating DSQ 0, and `maximal_ops`. Dependencies/integration: broad API coverage against `scx/common.bpf.h`; callbacks mostly no-op. Study note: this is an ABI/verification smoke test more than a behavior test.

## `sources/bpf-next/tools/testing/selftests/sched_ext/maximal.c`
Purpose: harness proving the maximal scheduler can load, attach auxiliary programs, and then attach/detach struct_ops successfully. Key detail: disables autoattach on `maximal_ops` map, then calls `maximal__attach()` before later explicit `bpf_map__attach_struct_ops()`. Risks/study notes: useful reference for skeletons containing both struct_ops and non-struct_ops attachables.

## `sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null.bpf.c`
Purpose: positive verifier test for `PTR_MAYBE_NULL` handling in `.dispatch` and `.yield` callbacks. Key symbols: `maybe_null_success_dispatch()` guards `p != NULL`, `maybe_null_success_yield()` guards `to`, and struct_ops `maybe_null_success`. Integration: companion negative skeletons intentionally omit the null checks. Study note: no runtime scheduler assertions; this file exists mainly to compile/load cleanly.

## `sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null.c`
Purpose: verifier-focused harness: the guarded skeleton must load, while two unguarded variants must fail to load. Dependencies/integration: uses `*_open_and_load()` for three skeletons and no struct_ops attach. Risks/study notes: tests verifier type rules rather than runtime behavior, so failures indicate static safety policy changes.

## `sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null_fail_dsp.bpf.c`
Purpose: negative verifier case for nullable `dispatch` argument misuse. Key symbol: `maybe_null_fail_dispatch()` dereferences `p->scx.dsq_vtime` without a null check. Integration: userspace expects `open_and_load()` to fail. Study note: minimal repro of verifier rejecting a maybe-null pointer dereference.

## `sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null_fail_yld.bpf.c`
Purpose: negative verifier case for nullable `yield` target misuse. Key symbol: `maybe_null_fail_yield()` unconditionally references `to->comm`/`to->pid`. Integration: paired with the positive version to check verifier annotations. Study note: demonstrates that `.yield`’s `to` pointer is also maybe-null.

## `sources/bpf-next/tools/testing/selftests/sched_ext/minimal.bpf.c`
Purpose: smallest possible sched_ext scheduler definition, containing only a name. Integration: used by multiple harnesses as the default-path scheduler and as a lightweight attach/unattach subject. Study note: good baseline for determining what the kernel supplies when no callbacks are provided.

## `sources/bpf-next/tools/testing/selftests/sched_ext/minimal.c`
Purpose: harness proving the minimal scheduler loads and attaches successfully. Dependencies/integration: standard open/load/attach/destroy path via generated skeleton and `scx_test.h`. Study note: baseline smoke test for core sched_ext availability.

## `sources/bpf-next/tools/testing/selftests/sched_ext/non_scx_kfunc_deny.bpf.c`
Purpose: negative verifier test ensuring SCX-only kfuncs cannot be called from non-SCX struct_ops programs. Key symbols: manual `__ksym` declaration for `scx_bpf_kick_cpu`, TCP congestion-control `struct_ops` sections, and offending `tcp_ca_ssthresh()` call. Dependencies/integration: uses `struct tcp_congestion_ops` instead of sched_ext ops, so verifier should reject load. Study note: this is an access-control/ABI boundary test, not a scheduler test.

## `sources/bpf-next/tools/testing/selftests/sched_ext/non_scx_kfunc_deny.c`
Purpose: userspace harness expecting `non_scx_kfunc_deny__load()` to fail. Integration: simple open/load/destroy without attach; pass means verifier rejection happened. Study note: protects context-sensitive kfunc namespace from cross-program leakage.

## `sources/bpf-next/tools/testing/selftests/sched_ext/numa.bpf.c`
Purpose: validates NUMA-aware SCX helpers by keeping tasks inside node-specific DSQs and selecting idle CPUs only within the task’s node. Important symbols: compat helpers `__COMPAT_scx_bpf_*_node`, `is_cpu_idle()`, `numa_select_cpu/enqueue/dispatch/init`, and rodata `__COMPAT_SCX_PICK_IDLE_IN_NODE`. Dependencies/integration: requires per-node idle support flag from userspace and creates one DSQ per node ID. Risks/study notes: this is a compatibility-sensitive test; it leans on `scx/compat` shims rather than hardwiring only newest helper names.

## `sources/bpf-next/tools/testing/selftests/sched_ext/numa.c`
Purpose: userspace harness for NUMA-aware scheduling test. Key configuration: sets rodata flag `SCX_PICK_IDLE_IN_NODE`, mutates `numa_ops->flags = SCX_OPS_BUILTIN_IDLE_PER_NODE`, attaches, sleeps, expects `SCX_EXIT_NONE`. Study note: the userspace-side flag mutation is essential because BPF logic assumes per-node idle accounting is enabled.

## `sources/bpf-next/tools/testing/selftests/sched_ext/peek_dsq.bpf.c`
Purpose: DSQ peek test covering empty peek, peek-after-insert identity, and multi-DSQ stress scanning with result export through a BPF array map. Important symbols: many global state variables, `peek_results` array map, `__COMPAT_scx_bpf_dsq_peek()`, `record_peek_result()`, `scan_dsq_pool()`, and two-phase enqueue/dispatch logic. Dependencies/integration: uses compat layer because DSQ peek may be kernel-version dependent; creates/destroys multiple DSQs in init/exit. Risks/study notes: this is stateful and debug-heavy; correctness relies on global mutable variables and sampling heuristics, so it is broader but potentially noisier than the simpler sched_ext tests.

## `sources/bpf-next/tools/testing/selftests/sched_ext/peek_dsq.c`
Purpose: userspace driver that attaches the peek scheduler, starts background workload threads, waits for enqueue activity, then inspects BPF globals and map contents. Key symbols: `workload_thread_fn()`, `print_observed_pids()`, timeout loop waiting for `enqueue_count`, and multiple textual checks comparing expected pointer/PID observations. Dependencies/integration: pthreads plus direct BPF map reads from `peek_results`. Risks/study notes: includes Unicode check/cross characters in output; pass criteria differ between native/compat mode using `debug_ksym_exists`, so interpretation depends on kernel feature availability.

## `sources/bpf-next/tools/testing/selftests/sched_ext/prog_run.bpf.c`
Purpose: validates that sched_ext kfuncs can be invoked from `BPF_PROG_TYPE_SYSCALL` via `bpf_prog_test_run_opts`. Key symbols: syscall prog `prog_run_syscall()` calling `scx_bpf_create_dsq()` and `scx_bpf_exit()`, plus `prog_run_ops.exit` for UEI recording. Integration: requires an attached scheduler so the syscall program has SCX context. Study note: combines userspace-driven test execution with scheduler-side exit observation.

## `sources/bpf-next/tools/testing/selftests/sched_ext/prog_run.c`
Purpose: harness for the syscall-program SCX kfunc test. Key flow: get FD for `prog_run_syscall`, attach `prog_run_ops`, execute via `bpf_prog_test_run_opts`, spin until UEI updates, assert unregistration by BPF with exit code `0xdeadbeef`. Risks/study notes: assumes UEI `kind` is written last; this ordering contract recurs in other tests.

## `sources/bpf-next/tools/testing/selftests/sched_ext/reload_loop.c`
Purpose: concurrency stress test for repeated scheduler attach/detach using the `maximal` skeleton from two threads. Key symbols: global `skel`, `threads[2]`, `do_reload_loop()` performing 1024 attach/destroy iterations, `force_exit` for cleanup. Dependencies/integration: reuses already-loaded maximal scheduler; no BPF file of its own because it piggybacks on `maximal.bpf.c`. Risks/study notes: tests control-plane race robustness rather than scheduler semantics; shared global skeleton means libbpf/kernel attach paths are the main target.

## `sources/bpf-next/tools/testing/selftests/sched_ext/rt_stall.bpf.c`
Purpose: minimal sched_ext scheduler used only to check whether RT tasks can starve SCX tasks. Key symbols: UEI exit recording and named `rt_stall_ops`. Integration: all substantive workload logic is in userspace; BPF side only needs a valid scheduler attachment. Study note: this is intentionally skeletal because the kernel’s ext deadline server behavior is what matters.

## `sources/bpf-next/tools/testing/selftests/sched_ext/rt_stall.c`
Purpose: measures runtime share between an RT FIFO task and a competing EXT/FAIR task pinned to one core, ensuring EXT gets at least ~4% CPU and thus is not stalled. Important symbols: `sched_stress_test()`, `/proc/<pid>/stat` parsing in `get_process_runtime()`, readiness pipes, alternating attach/unattach of `rt_stall_ops`, and ext-server support check via `__COMPAT_struct_has_field("rq", "ext_server")`. Dependencies/integration: needs privileges for `sched_setscheduler(SCHED_FIFO)`, one-core pinning, readable `/proc`, and kselftest output APIs in addition to `scx_test.h`. Risks/study notes: timing/perf sensitive and host-intrusive; threshold-based runtime assertions are empirical, not strict functional proofs.

## `sources/bpf-next/tools/testing/selftests/sched_ext/runner.c`
Purpose: serial test runner for all sched_ext selftests, with constructor-based registration and KTAP-like `ok/not ok` output per test. Important symbols: global registry `__scx_tests`, `scx_test_register()`, `run_test()`, filter/list/quiet flags, and summary of passed/skipped/failed tests. Dependencies/integration: linked with every testcase object; serial execution is required because only one host-wide sched_ext scheduler can be loaded at a time. Risks/study notes: `cleanup()` is skipped if `setup()` fails or skips by design; output buffering is explicitly flushed before tests to avoid duplicated preambles after `fork()`.

## `sources/bpf-next/tools/testing/selftests/sched_ext/scx_test.h`
Purpose: shared mini-framework for sched_ext userspace tests. Important symbols: `enum scx_test_status`, `struct scx_test`, `REGISTER_SCX_TEST`, assertion/failure macros, and enum-reading helpers `SCX_ECODE_VAL`/`SCX_KIND_VAL`. Dependencies/integration: builds on `scx/common.h` and `scx/compat.h`; tests rely on constructor registration into `runner.c`. Study note: macros cast compared values to `u64`, so negative-value diagnostics are not especially pretty but are consistent across tests.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl.bpf.c`
Purpose: checks that default `ops.select_cpu()` dispatches directly to local CPUs when possible, bypassing `ops.enqueue()` for the test tasks. Key symbols: `saw_local`, `task_is_test()`, enqueue callback inspecting idle cpumask and then always inserting global. Integration: userspace forks many children named by executable so BPF can detect them via `comm`. Study note: `saw_local` becoming true would indicate unexpected enqueue involvement on an idle local path.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl.c`
Purpose: harness for default select_cpu behavior. Key flow: attach scheduler, fork `NUM_CHILDREN=1028`, wait for exit, assert `!saw_local`. Risks/study notes: large child count is used to create many wakeups and maximize default helper exercise.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.bpf.c`
Purpose: validates `scx_bpf_select_cpu_dfl()` when direct dispatch is disabled and enqueue must honor a “force local” decision manually. Important symbols: task-storage `task_ctx_stor`, manual `__ksym` declaration of `scx_bpf_select_cpu_dfl`, `force_local` flag, `select_cpu_dfl_nodispatch_enqueue()`, and `init_task()` storage creation. Dependencies/integration: demonstrates carrying selection metadata from `select_cpu` into `enqueue`. Study note: unlike the previous test, `saw_local` should become true because enqueue performs the local insert.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.c`
Purpose: userspace harness asserting the nodispatch path eventually uses local DSQs. Key check: after many children, `skel->bss->saw_local` must be true. Integration: same structure as other fork-heavy CPU selection tests. Study note: complements `select_cpu_dfl.c` by proving the alternate contract works.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch.bpf.c`
Purpose: validates explicit direct dispatch to built-in local/global DSQs from `ops.select_cpu()`. Key symbols: idle test via `scx_bpf_test_and_clear_cpu_idle()`, fallback `scx_bpf_pick_idle_cpu()`, and final `scx_bpf_dsq_insert()` to `SCX_DSQ_LOCAL` or `SCX_DSQ_GLOBAL`. Integration: simple scheduler whose success is “no crash/eject under load”. Study note: useful minimal example of manual direct-dispatch logic.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch.c`
Purpose: harness attaching the above scheduler, forking many children, and treating clean completion as pass. Integration: standard sched_ext runner pattern. Study note: no explicit state export; behavioral validation is implicit.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch_bad_dsq.bpf.c`
Purpose: negative test for direct dispatch to an invalid DSQ ID in `ops.select_cpu()`. Key symbol: `scx_bpf_dsq_insert(p, 0xcafef00d, ...)`, with UEI exit recording. Integration: userspace expects an error exit. Study note: one of several small “graceful failure” probes around direct-dispatch misuse.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch_bad_dsq.c`
Purpose: harness asserting the bad-DSQ direct-dispatch case causes `SCX_EXIT_ERROR` after attach. Dependencies/integration: standard skeleton lifecycle. Study note: parallel in structure to the vtime/bogus-DSQ tests.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch_dbl_dsp.bpf.c`
Purpose: negative test for double direct-dispatch from a single `ops.select_cpu()` invocation. Key symbol: two back-to-back `scx_bpf_dsq_insert(... SCX_DSQ_GLOBAL ...)` calls. Integration: exit recorded via UEI for userspace verification. Study note: tests kernel enforcement of “dispatch exactly once” semantics.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch_dbl_dsp.c`
Purpose: userspace harness for the double-dispatch rejection case. Key check: attach, sleep, assert `SCX_EXIT_ERROR`. Study note: same minimal pattern as other negative sched_ext tests.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_vtime.bpf.c`
Purpose: validates direct vtime dispatch from `ops.select_cpu()` into a non-built-in DSQ, with vtime accounting updated on running/stopping. Important symbols: `VTIME_DSQ`, `vtime_now`, `task_vtime()`, `select_cpu_vtime_select_cpu()`, `dispatch()`, `running()`, `stopping()`, `enable()`, and `consumed`. Dependencies/integration: uses `scx_bpf_dsq_insert_vtime()` plus explicit DSQ creation in sleepable init. Study note: this is a compact example of a vtime scheduler with direct-dispatch ingress and dispatch-time local consumption.

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_vtime.c`
Purpose: harness that checks the vtime scheduler actually consumed from the custom DSQ after a brief run. Key assertions: `consumed` false before attach, true after one second. Integration: pass is based on BPF global state rather than UEI exit. Study note: proves enqueue flags/vtime survive the direct-dispatch path.

## `sources/bpf-next/tools/testing/selftests/sched_ext/test_example.c`
Purpose: selftest-of-the-test-framework, validating `setup`/`run`/`cleanup` callback order and context passing. Important symbols: static booleans for callback phases, shared `context`, and `REGISTER_SCX_TEST(&example)`. Integration: runs under the same `runner` as real tests, so it checks framework plumbing in situ. Study note: `cleanup()` uses `SCX_BUG_ON` rather than returning a failure code, so framework contract violations are fatal.

## `sources/bpf-next/tools/testing/selftests/sched_ext/total_bw.c`
Purpose: verifies `total_bw` values in `/sys/kernel/debug/sched/debug` stay consistent across CPUs before loading, while loaded, and after unloading a minimal scheduler. Important symbols: `total_bw_ctx`, CPU stress generation, `read_total_bw_values()`, `verify_total_bw_consistency()`, `fetch_verify_total_bw()`. Dependencies/integration: requires readable debugfs scheduler diagnostics, pthreads, and the minimal scheduler skeleton for attach/unattach. Risks/study notes: performance/timing sensitive and debugfs-format dependent; it only checks numeric consistency, not correctness of the absolute bandwidth value.

## `sources/bpf-next/tools/testing/selftests/sched_ext/util.c`
Purpose: tiny file utility layer for sched_ext tests. Key symbols: `read_text()`, `write_text()`, `file_read_long()`, `file_write_long()`. Integration: used by hotplug tests to manipulate sysfs CPU online files. Risks/study notes: `write_text()` always uses `O_APPEND`, which is fine for many sysfs one-value files but is still a non-obvious choice; callers treat any nonpositive write/read as failure.

## `sources/bpf-next/tools/testing/selftests/sched_ext/util.h`
Purpose: header exposing the simple long-valued file read/write helpers. Integration: shared by userspace sched_ext tests such as hotplug. Study note: API is intentionally tiny and side-effectful, matching sysfs/debugfs usage.

## `sources/bpf-next/tools/testing/selftests/seccomp/Makefile`
Purpose: builds seccomp selftest binaries `seccomp_bpf` and `seccomp_benchmark`. Key config: `CFLAGS += -Wl,-no-as-needed -Wall $(KHDR_INCLUDES)`, `LDFLAGS += -lpthread`, `LDLIBS += -lcap`, `include ../lib.mk`. Integration: standard selftests build with extra linker flags for seccomp/capability usage. Study note: benchmark is treated as a generated test program even though its header notes it is not strictly a correctness test.

## `sources/bpf-next/tools/testing/selftests/seccomp/seccomp_benchmark.c`
Purpose: seccomp performance benchmark comparing native `getpid()` against one/two bitmap-compatible filters and three/four full filters, then checking rough expected relationships. Important symbols: `timing()`, `calibrate()`, `approx()`, `compare()`, CPU `affinity()`, and progressively installed seccomp BPF filter programs via `prctl(PR_SET_SECCOMP, ...)`. Dependencies/integration: uses kselftest result APIs for benchmark assertions, seccomp/filter kernel APIs, and shell-outs to `uname`/`grep` for environment info. Risks/study notes: intentionally noisy and heuristic; result comparisons allow ~10% slack and may skip expectations if measurements overflow or bitmap optimizations appear unsupported.
