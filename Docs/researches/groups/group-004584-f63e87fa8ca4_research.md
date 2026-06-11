## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_branches.c`
- Purpose: validates `bpf_read_branch_records()` through perf-event attached BPF, with both correctly configured hardware branch sampling and a negative software-event case.
- Key symbols/config: `check_good_sample()`, `check_bad_sample()`, `test_perf_branches_common()`, `test_perf_branches_hw()`, `test_perf_branches_no_hw()`; `perf_event_attr` uses `PERF_SAMPLE_BRANCH_STACK`, `PERF_SAMPLE_BRANCH_USER | PERF_SAMPLE_BRANCH_ANY`, pins execution to CPU 0, and waits for `skel->bss->run_cnt`.
- Dependencies/integration: `test_perf_branches.skel.h`, libbpf perf attach APIs, selftest `CHECK/ASSERT` helpers; integrates with perf infrastructure and BPF skeleton BSS outputs (`written_*`, `required_size_out`, `valid`).
- Risks/study notes: content correctness of branch entries is intentionally not decoded; test mostly checks sizes/error codes and skips on unsupported PMU/LBR setups (`ENOENT`, `EOPNOTSUPP`, `EINVAL`).

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_buffer.c`
- Purpose: exercises libbpf `perf_buffer` plumbing across all online CPUs, verifying per-CPU delivery, polling, buffer enumeration, and manual consumption.
- Key symbols/config: `on_sample()` marks seen CPUs, `trigger_on_cpu()` sets thread affinity and triggers the kprobe path, `serial_test_perf_buffer()` loads `test_perf_buffer` and uses `perf_buffer__new/poll/consume_buffer`.
- Dependencies/integration: `test_perf_buffer.skel.h`, `parse_cpu_mask_file()`, `libbpf_num_possible_cpus()`, perf-buffer map `perf_buf_map`, and a PID filter map `my_pid_map`.
- Risks/study notes: ASan is disabled on the sample callback due to mmap-backed data; behavior depends on CPU online mask accuracy and affinity support, and the test assumes distinct per-CPU buffer FDs.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_event_stackmap.c`
- Purpose: validates stack-trace and branch-stack capture from a perf-event BPF program by generating a predictable user call chain.
- Key symbols/config: `func_1`..`func_6` are `noinline` to preserve frames; `test_perf_event_stackmap()` configures a hardware cycles event with `PERF_SAMPLE_IP | PERF_SAMPLE_BRANCH_STACK | PERF_SAMPLE_CALLCHAIN` and `PERF_SAMPLE_BRANCH_CALL_STACK`.
- Dependencies/integration: `perf_event_stackmap.skel.h`, perf attach via `bpf_program__attach_perf_event()`, CPU affinity to CPU 0, and skeleton `data` fields `stackid_*`/`stack_*`.
- Risks/study notes: skips if the PMU event is unsupported; the assertions are sentinel-style (`== 2`) and rely on BPF-side conventions not shown here.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_link.c`
- Purpose: tests `BPF_LINK_TYPE_PERF_EVENT` lifecycle, info lookup, and detach-on-link-close semantics.
- Key symbols/config: `burn_cpu()` drives perf samples; `test_perf_link()` creates a software CPU-clock perf event, uses `bpf_link_create(..., BPF_PERF_EVENT, ...)`, then checks `bpf_link_get_info_by_fd()` and `skel->bss->run_cnt`.
- Dependencies/integration: `test_perf_link.skel.h`, `testing_helpers.h` for `get_time_ns()`/`kern_sync_rcu()`, kernel perf_event API, and low-level link syscalls instead of skeleton attach helpers.
- Risks/study notes: timeout-based execution can be flaky on very slow systems; the RCU sync step is important to exclude in-flight callbacks after closing the link FD.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_skip.c`
- Purpose: checks that a perf-event BPF program can suppress or allow individual breakpoint samples, affecting both `SIGIO` and `SIGTRAP`.
- Key symbols/config: installs `handle_sigio()`/`handle_sigtrap()`, creates a `PERF_TYPE_BREAKPOINT` execute breakpoint on `test_function()`, enables `attr.sigtrap`, refreshes only one sample with `PERF_EVENT_IOC_REFRESH`, and toggles `skel->bss->ip`.
- Dependencies/integration: `test_perf_skip.skel.h`, `linux/hw_breakpoint.h`, async perf signaling via `fcntl(F_SETFL, O_ASYNC)` and `F_SETOWN_EX`, perf-event BPF attach.
- Risks/study notes: breakpoint perf support is architecture/kernel dependent and can skip; signal-count assertions depend on strict sample accounting and on BPF rejection not consuming the refresh budget.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning.c`
- Purpose: broad libbpf map pinning regression test covering auto-pinning, reuse of pinned maps, explicit pin-path changes, cleanup on load failure, custom pin roots, and reuse-by-FD.
- Key symbols/config: `get_map_id()` reads `bpf_map_info.id`; `test_pinning()` works with `test_pinning.bpf.o`/`test_pinning_invalid.bpf.o`, paths under `/sys/fs/bpf`, and `bpf_object_open_opts.pin_root_path = "/sys/fs/bpf/custom"`.
- Dependencies/integration: raw object-file loading APIs (`bpf_object__open_file/load/close`), map pin APIs (`bpf_map__pin`, `bpf_object__pin_maps`, `bpf_object__unpin_maps`, `bpf_map__set_pin_path`, `bpf_map__reuse_fd`), filesystem syscalls (`stat`, `unlink`, `rmdir`).
- Risks/study notes: heavily stateful and filesystem-dependent; cleanup is manual and partial failures matter because the test checks rollback behavior after `-EINVAL` parameter mismatch.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning_devmap_reuse.c`
- Purpose: regression test for pinned devmap reuse semantics when pin targets are swapped underneath a previously loaded object.
- Key symbols/config: loads `test_pinning_devmap` twice, destroys the first skeleton to prove refcount safety, swaps `/sys/fs/bpf/pinmap1` and `pinmap2` with `renameat2(..., RENAME_EXCHANGE)`, then expects a third load to fail.
- Dependencies/integration: `test_pinning_devmap.skel.h`, kernel pinning/reuse behavior encoded in the skeleton's map definitions.
- Risks/study notes: relies on existing pinned paths established by the BPF object; good file for studying how devmap identity is tied to pin-path content, not just filenames.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning_htab.c`
- Purpose: minimal check that selected hash-map variants can be pinned and unpinned successfully.
- Key symbols/config: `unpin_map()` opens/loads `test_pinning_htab`, finds a named map, pins it to a supplied path, then unpins it; `test_pinning_htab()` runs subtests for `timer_prealloc` and `timer_no_prealloc`.
- Dependencies/integration: `test_pinning_htab.skel.h`, libbpf map lookup/pin/unpin APIs.
- Risks/study notes: focused smoke test only; it does not inspect map identity or reuse, just operation success across map configuration variants.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pkt_access.c`
- Purpose: tests a TC classifier BPF object against canned IPv4 and IPv6 packets using `BPF_PROG_TEST_RUN`.
- Key symbols/config: loads `./test_pkt_access.bpf.o` as `BPF_PROG_TYPE_SCHED_CLS`; `bpf_test_run_opts.repeat = 100000`; feeds `pkt_v4` then `pkt_v6` and checks `topts.retval`.
- Dependencies/integration: `network_helpers.h` packet fixtures and generic test-run helpers rather than skeletons.
- Risks/study notes: purely functional black-box test; high repeat count also exercises runtime path and JIT/interpreter stability.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pkt_md_access.c`
- Purpose: smaller TC test-run smoke test for packet metadata access.
- Key symbols/config: loads `./test_pkt_md_access.bpf.o`, uses `pkt_v4`, `repeat = 10`, and checks only `err` and `retval`.
- Dependencies/integration: same `bpf_prog_test_load()`/`bpf_prog_test_run_opts()` flow as `pkt_access.c`, using `network_helpers.h`.
- Risks/study notes: narrow coverage; useful mainly as a minimal verifier/runtime regression for metadata reads.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/preempt_lock.c`
- Purpose: dispatch wrapper for generated `preempt_lock` skeleton-based tests.
- Key symbols/config: `test_preempt_lock()` is just `RUN_TESTS(preempt_lock)`.
- Dependencies/integration: `preempt_lock.skel.h` and the selftest macro framework, which implies subtests and expectations live in the BPF-side test definition.
- Risks/study notes: almost all logic is hidden in the skeleton/BPF object, so this file is only a registration/integration shim.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/preempted_bpf_ma_op.c`
- Purpose: stress test for concurrent BPF memory-allocation operations under preemption/concurrency pressure.
- Key symbols/config: `ALLOC_THREAD_NR=4`, `ALLOC_LOOP_NR=512`; `run_alloc_prog()` pins threads to CPU 0 and repeatedly runs per-thread test programs `test0`..`test3`; shared stop/error flag is `skel->bss->nomem_err`.
- Dependencies/integration: `preempted_bpf_ma_op.skel.h`, `bpf_prog_test_run_opts()`, dynamic program lookup by name, pthread creation/join.
- Risks/study notes: concurrency-sensitive; it ORs runtime and BPF return errors into `run_err`, so any transient issue is sticky and visible after joins.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prepare.c`
- Purpose: tests libbpf `bpf_object__prepare()` semantics both before load and through a later full load/test-run path.
- Key symbols/config: `check_prepared()` treats map FDs as the preparedness signal; `test_prepare_no_load()` checks `prepare()` alone, `test_prepare_load()` follows with `prepare__load()` and a packet test run against `skel->progs.program`.
- Dependencies/integration: `prepare.skel.h`, `network_helpers.h`, `bpf_test_run_opts`, and libbpf object state management.
- Risks/study notes: the core observable is map FD allocation before program load; useful for understanding new libbpf object lifecycle stages rather than BPF logic itself.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pro_epilogue.c`
- Purpose: top-level test entry for epilogue patching features, plus a focused tail-call epilogue behavior test.
- Key symbols/config: `test_tailcall()` loads `epilogue_tailcall`, attaches struct_ops via `bpf_map__attach_struct_ops()`, runs `syscall_epilogue_tailcall`, and expects `args.a == 10001` and doubled retval to prove only the callee epilogue ran.
- Dependencies/integration: multiple skeletons (`pro_epilogue`, `epilogue_exit`, `pro_epilogue_with_kfunc`, etc.), struct_ops attach, and `bpf_prog_test_run_opts()` with custom `ctx_in`.
- Risks/study notes: assertions encode subtle compiler/patching semantics around tail calls and epilogues; this file is a good map of scenarios but not their implementation details.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/probe_read_user_str.c`
- Purpose: validates that BPF string-reading helpers copy user strings correctly and trim trailing garbage.
- Key symbols/config: `test_one_str()` writes a source string into a stack buffer padded with `1`s, exposes it via `skel->bss->user_ptr`, triggers the attached tracepoint with `usleep(1)`, then checks `skel->bss->ret` and copied buffer contents.
- Dependencies/integration: `test_probe_read_user_str.skel.h`, BSS coordination for `pid`, `user_ptr`, `ret`, and destination `buf`.
- Risks/study notes: relies on asynchronous tracepoint execution after `usleep(1)`; good example of user-memory helper validation without direct syscalls into the helper.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/probe_user.c`
- Purpose: checks user-memory probe read/write from kprobes on `connect`-related syscalls, including architecture-specific variants.
- Key symbols/config: program set includes `handle_sys_connect` and `handle_sys_socketcall` on s390x; initializes `test_pro.bss` with `test_pid`, attaches found programs, performs a real `connect()`, then verifies saved original sockaddr and modified current sockaddr.
- Dependencies/integration: raw object loading from `test_probe_user.bpf.o`, BSS map initialization via `bpf_map__set_initial_value()`, kprobe attach, socket syscalls.
- Risks/study notes: architecture and syscall ABI sensitive; the BSS struct layout in userspace must match the BPF-side `.bss` definition exactly.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prog_array_init.c`
- Purpose: tests initialization/use of a program array map leading to a known final value.
- Key symbols/config: opens skeleton, sets `rodata->my_pid`, loads, attaches `entry` to raw tracepoint `sys_enter`, sleeps briefly, and asserts `skel->bss->value == 42`.
- Dependencies/integration: `test_prog_array_init.skel.h`, raw tracepoint attach, RO-data configuration before load.
- Risks/study notes: extremely compact; almost all interesting behavior is in the BPF side, likely around tail calls or initial prog-array population.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prog_run_opts.c`
- Purpose: validates `bpf_prog_test_run_opts()` output sizing, errno handling, repeat accounting, and runtime stats integration.
- Key symbols/config: `check_run_cnt()` reads `bpf_prog_info.run_cnt`; first run intentionally uses too-small `data_out` buffer to expect `ENOSPC` while still getting full `data_size_out`, second run omits output and repeats twice.
- Dependencies/integration: `test_pkt_access.skel.h`, `bpf_enable_stats(BPF_STATS_RUN_TIME)`, `network_helpers.h`, `bpf_prog_get_info_by_fd()`.
- Risks/study notes: key nuance is that a test run can fail with `ENOSPC` yet still produce a meaningful retval and accurate required output size.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/prog_tests_framework.c`
- Purpose: self-test for the selftest framework itself: subtest bookkeeping and expected-message matching.
- Key symbols/config: `clear_test_state()`, `test_prog_tests_framework()` checks `skip_cnt/error_cnt/subtest_num`; `test_prog_tests_framework_expected_msgs()` feeds `validate_msgs()` with positive and negative substring patterns.
- Dependencies/integration: global `env.test_state`/`env.subtest_state`, `testing_helpers.h`, and the framework’s logging buffer behavior.
- Risks/study notes: useful for understanding harness semantics, especially how skipped/failed subtests affect counters and how negative expected-message patterns are represented.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ptr_untrusted.c`
- Purpose: checks propagation/use of untrusted pointer-derived data across LSM and raw tracepoint programs.
- Key symbols/config: attaches `lsm_run` first, then `raw_tp_run` to `sched_switch`; BPF side apparently copies the tracepoint name into `skel->bss->tp_name`, which is compared to `"sched_switch"`.
- Dependencies/integration: `test_ptr_untrusted.skel.h`, LSM attach support, raw tracepoint attach.
- Risks/study notes: the ordering of attachments matters because the raw tracepoint is expected to trigger the LSM path; minimal host-side assertions leave semantics mostly in BPF.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/queue_stack_map.c`
- Purpose: validates queue-map vs stack-map semantics through a TC program that pops from one map and pushes into another.
- Key symbols/config: `MAP_SIZE=32`; picks `test_queue_map.bpf.o` or `test_stack_map.bpf.o`, preloads `map_in`, then for each run checks `iph.daddr` equals expected pop order and later drains `map_out` to verify pushed `saddr * 5` values.
- Dependencies/integration: raw object loading, `network_helpers.h` packet fixture mutation, `bpf_find_map()`, queue/stack map helper behavior.
- Risks/study notes: mutates global `pkt_v4.iph.saddr` and restores it at exit; good for studying FIFO/LIFO differences in helper-backed maps.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_null.c`
- Purpose: tests raw tracepoint handling of NULL-like inputs and expected failure cases.
- Key symbols/config: first runs `RUN_TESTS(raw_tp_null_fail)`, then loads `raw_tp_null`, sets current TID in BSS, attaches, triggers `trigger_module_test_read(2)`, and expects invocation counter `i == 3`.
- Dependencies/integration: `raw_tp_null.skel.h`, `raw_tp_null_fail.skel.h`, test module trigger helper.
- Risks/study notes: depends on external module trigger behavior; positive-path host assertions are small, so detailed semantics live in the BPF programs.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_test_run.c`
- Purpose: validates `BPF_PROG_TEST_RUN` for raw tracepoint programs, including per-CPU execution and argument sizing.
- Key symbols/config: attached program observes task rename via `/proc/self/comm`; then test-runs `rename` with `ctx_in = args`, `BPF_F_TEST_RUN_ON_CPU`, checks too-small `ctx_size_in` failure, iterates all online CPUs, and verifies invalid-CPU/flag errors (`ENXIO`, `EINVAL`).
- Dependencies/integration: `test_raw_tp_test_run.skel.h`, CPU mask parsing, `/proc/self/comm`, raw tracepoint attach plus test-run path.
- Risks/study notes: good reference for test-run CPU semantics; BPF side stores selected CPU in `skel->data->on_cpu`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_writable_reject_nbd_invalid.c`
- Purpose: negative verifier/runtime test for raw-tracepoint-writable access beyond the end of `struct nbd_request`.
- Key symbols/config: hand-written instruction stream loads `ctx->buf`, reads one byte at offset `sizeof(struct nbd_request)`, loads as `BPF_PROG_TYPE_RAW_TRACEPOINT_WRITABLE`, and expects `bpf_raw_tracepoint_open("nbd_send_request", ...)` to fail.
- Dependencies/integration: direct `bpf_prog_load()`, `linux/nbd.h`, writable raw tracepoint attach path, verifier log buffer.
- Risks/study notes: distinguishes program load success from attach-time rejection; useful ABI-sensitive coverage around tracepoint buffer bounds.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_writable_test_run.c`
- Purpose: checks that an attached writable raw tracepoint can affect another program’s `bpf_prog_test_run_opts()` execution, then that behavior disappears after detach.
- Key symbols/config: writable trace program stores `42` into tracepoint buffer and returns; socket-filter test program returns `0`; after attaching to `bpf_test_finish`, first test-run is expected to return `42`, second (after closing tp FD) to return `0`.
- Dependencies/integration: direct `bpf_prog_load()`, `bpf_raw_tracepoint_open()`, test-run over a socket-filter program, verifier log options.
- Risks/study notes: marked `serial_` because it conflicts with other tests; it relies on global tracepoint side effects during test-run.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rbtree.c`
- Purpose: comprehensive host-side driver for rbtree helper tests: success cases, expected verifier/BTF failures, search behavior, and kptr-backed search.
- Key symbols/config: focused subtests execute named BPF programs (`rbtree_add_nodes`, `rbtree_first_and_remove`, `rbtree_api_release_aliasing`, etc.) via `bpf_prog_test_run_opts()` and inspect skeleton `data`; macros `BTF_FAIL_TEST`/`RUN_BTF_FAIL_TEST` generate negative-load tests.
- Dependencies/integration: multiple skeletons (`rbtree`, `rbtree_fail`, `rbtree_search`, `rbtree_search_kptr`, BTF-fail variants), packet fixture input, selftest subtest framework.
- Risks/study notes: good entry point for rbtree API surface; host assertions encode expected logical effects, but ordering/ownership rules are implemented in BPF and verifier behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rcu_read_lock.c`
- Purpose: validates verifier enforcement and runtime behavior of `bpf_rcu_read_lock()` regions, rcuptr acquisition/use, and related sleepable/non-sleepable constraints.
- Key symbols/config: `test_success()` selectively autoloads many programs before load/attach and checks task storage/cgroup ID; `test_inproper_region()` and `test_rcuptr_misuse()` iterate named negative programs expected to fail load.
- Dependencies/integration: `rcu_read_lock.skel.h`, cgroup helpers (`test__join_cgroup`, `get_cgroup_id`), `sys_gettid()`, autoload toggling by program name.
- Risks/study notes: most semantics are verifier-side; spelling `inproper_region_tests` is preserved from source. This file is useful for cataloging many invalid patterns by program name.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rdonly_maps.c`
- Purpose: tests readonly map-driven loop behavior by attaching different raw-tracepoint programs and inspecting `.bss` counters.
- Key symbols/config: subtests `skip_loop`, `part_loop`, `full_loop` each expect specific `iters` and `sum`; BSS struct is written/reset through the `.bss` map before each attach/run.
- Dependencies/integration: raw object `test_rdonly_maps.bpf.o`, `.bss` map lookup/update, raw tracepoint attach to `sys_enter`.
- Risks/study notes: reuses one loaded object and swaps programs by name, so state reset via `.bss` map is essential to isolate subtests.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/read_vsyscall.c`
- Purpose: verifies helper return codes when reading the x86-64 vsyscall page through various kernel/user read helpers.
- Key symbols/config: guarded by `__x86_64__`; `all_read[]` maps helper names to expected errors (`-ERANGE` or `-EFAULT`); test sets `skel->bss->user_ptr = VSYSCALL_ADDR`, triggers once, and checks the returned code array.
- Dependencies/integration: `read_vsyscall.skel.h`, `asm/vsyscall.h`, BPF-side helper dispatch/result collection.
- Risks/study notes: skips on non-x86; intentionally notes that userspace may not map vsyscall, but error-code expectations remain stable.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/recursion.c`
- Purpose: checks recursion protection/accounting for map-triggered BPF execution.
- Key symbols/config: attaches `recursion`, deletes from `hash1` and `hash2` twice each to drive `pass1`/`pass2` counters, then reads `bpf_prog_info.recursion_misses` from program `on_delete` and expects `2`.
- Dependencies/integration: `recursion.skel.h`, map delete side effects, program info query.
- Risks/study notes: concise but useful for understanding how the kernel records prevented recursive invocations separately from successful passes.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/recursive_attach.c`
- Purpose: tests rejection of recursive tracing-program attachment chains, reattach edge cases, and repeated attach/detach stress.
- Key symbols/config: `test_recursive_fentry_chain()` creates target plus two tracing skeletons and sets attach targets with `bpf_program__set_attach_target()`; second load must fail. `test_fentry_attach_btf_presence()` exercises reattach after manual `bpf_link_create()`. `test_fentry_attach_stress()` loops 1000 open/load/attach/destroy cycles while another thread runs the target.
- Dependencies/integration: `fentry_recursive.skel.h`, `fentry_recursive_target.skel.h`, low-level link creation, pthreads, test-run against target program FD.
- Risks/study notes: targets subtle trampoline/attach metadata lifetime rules; good file for studying tracing attach invariants under load and detach.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/refcounted_kptr.c`
- Purpose: drives both generated and explicit tests for refcounted kptr behavior, including wrong-owner removals and per-CPU hash refcount leak detection.
- Key symbols/config: `RUN_TESTS(refcounted_kptr[_fail])`; `test_refcounted_kptr_wrong_owner()` runs three named programs and expects success return paths; `test_percpu_hash_refcounted_kptr_refcount_leak()` updates `percpu_hash`, runs a leak-inducing program, rewrites the element, then checks leak state with another program.
- Dependencies/integration: `refcounted_kptr.skel.h`, `network_helpers.h`, per-CPU value sizing via `libbpf_num_possible_cpus()`.
- Risks/study notes: explicit per-CPU map buffer sizing is important; return values `2` and `1` are BPF-defined result codes rather than generic errors.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/reference_tracking.c`
- Purpose: generic loader test for programs in `test_sk_lookup_kern.bpf.o`, using program names to decide whether load should succeed or fail.
- Key symbols/config: opens iterator object with custom `object_name = "ref_track"` and `relaxed_maps = true`, then for each program opens a fresh object, enables autoload only for that program, and treats names starting with `"err_"` as expected verifier failures.
- Dependencies/integration: libbpf object/program iteration, temporary suppression of libbpf logging during expected failures.
- Risks/study notes: entirely load-time/verifier oriented; no runtime attach. Naming convention is the key contract between BPF source and this harness.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/reg_bounds.c`
- Purpose: large verifier-model validation harness for scalar range propagation, branch-taken reasoning, and cross-domain casting between `u64/u32/s64/s32`.
- Key symbols/config: core abstractions are `enum num_t`, `struct range`, `struct reg_state`, simulation helpers (`range_cast`, `range_refine`, `reg_state_cond`, `sim_case`), verifier-program generator `load_range_cmp_prog()`, and log parsers `parse_reg_state()`/`parse_range_cmp_log()`. It supports crafted, generated, and random cases, with env knobs `SLOW_TESTS`, `REG_BOUNDS_MAX_FAILURE_CNT`, `REG_BOUNDS_RAND_CASE_CNT`, `REG_BOUNDS_RAND_SEED`.
- Dependencies/integration: direct raw-tracepoint BPF instruction synthesis, verifier log parsing, selftest verbosity controls, time/progress reporting, and many exported subtest entrypoints partitioned by init/compare domains.
- Risks/study notes: this is a host-side mathematical oracle plus verifier-log checker, not a normal BPF runtime test. It is state-heavy, intentionally skips two-arc cases it cannot represent precisely, and is the key file for understanding expected verifier scalar-bound semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/res_spin_lock.c`
- Purpose: tests resource spin-lock deadlock detection, both simple same-order cases and multithreaded ABBA contention.
- Key symbols/config: `test_res_spin_lock_failure()` delegates fail cases; `spin_lock_thread()` repeatedly test-runs `res_spin_lock_test_AB`; `test_res_spin_lock_success()` runs `res_spin_lock_test`, `res_spin_lock_test_held_lock_max`, then 16 threads against `AB` while the main thread runs `BA` until `-EDEADLK` appears in retval and `skel->bss->err`.
- Dependencies/integration: `res_spin_lock.skel.h`, `res_spin_lock_fail.skel.h`, `network_helpers.h`, `READ_ONCE/WRITE_ONCE`, `get_nprocs()`, pthreads.
- Risks/study notes: concurrency/timing dependent; `skip` is static/global and not reset here, so repeated entry in one process would matter, though selftests usually call once.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/resolve_btfids.c`
- Purpose: validates compile-time BTF ID macros (`BTF_ID_LIST`, `BTF_SET_START`, etc.) against actual IDs parsed from a test BTF blob.
- Key symbols/config: `test_symbols[]` is the expected symbol table; local/global BTF ID lists and a BTF set are emitted in C/asm; `resolve_symbols()` parses `resolve_btfids.test.o.BTF` and populates IDs by kind/name matching.
- Dependencies/integration: `bpf/btf.h`, kernel BTF ID macros from `<linux/btf_ids.h>`, raw BTF parsing APIs, linker/section layout via inline asm alignment.
- Risks/study notes: ABI/build-tooling oriented rather than runtime; a good file for understanding how generated `.BTF_ids` metadata is validated from userspace.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ringbuf.c`
- Purpose: broad ring-buffer API test suite covering mmap protections, polling/consumption, wakeup modes, direct ring introspection, consume batching, key-as-record use, write rejection, and overwrite mode accounting.
- Key symbols/config: global `ringbuf`, sample callback `process_sample()`, helpers `trigger_samples()`/`poll_thread()`, and subtests `ringbuf_subtest`, `ringbuf_n_subtest`, `ringbuf_map_key_subtest`, `ringbuf_write_subtest`, `ringbuf_overwrite_mode_subtest`. It checks BPF-side counters (`dropped`, `total`, `discarded`, positions, flags) and libbpf ring APIs (`ring__*`, `ring_buffer__*`).
- Dependencies/integration: multiple local skeletons (`test_ringbuf*.lskel.h`), `mmap/mremap/mprotect`, pthreads, syscalls to trigger BPF, `BPF_RB_NO_WAKEUP` and `BPF_RB_FORCE_WAKEUP`.
- Risks/study notes: very stateful and timing-sensitive, especially background poll/wakeup tests. It is the main host-side reference for ringbuf mmap ABI and user-space consumption semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ringbuf_multi.c`
- Purpose: validates multi-ring `ring_buffer` aggregation and dynamic ring addition, including ringbuf-in-map setup.
- Key symbols/config: `process_sample()` expects seq `0` on ring 1 and seq `1` on ring 2; `test_ringbuf_multi()` resizes `ringbuf1` pre-load, creates a ringbuf prototype map, sets it as inner map for `ringbuf_hash`, adds `ringbuf2` with `ring_buffer__add()`, then triggers ring-targeted samples.
- Dependencies/integration: `test_ringbuf_multi.skel.h`, `bpf_map__set_inner_map_fd()`, libbpf ring aggregation APIs, `epoll`-backed poll path via `ring_buffer__poll()`.
- Risks/study notes: checks that previously obtained `struct ring *` pointers remain valid after `ring_buffer__add()`, which is an API-contract detail worth noting.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/section_names.c`
- Purpose: table-driven validation of libbpf section-name to program-type/attach-type mapping.
- Key symbols/config: `struct sec_name_test tests[]` enumerates accepted and rejected section names; `test_prog_type_by_name()` calls `libbpf_prog_type_by_name()`, `test_attach_type_by_name()` calls `libbpf_attach_type_by_name()`.
- Dependencies/integration: pure libbpf parser behavior, no BPF object loading required.
- Risks/study notes: static compatibility matrix; useful as a compact reference for legacy and current section naming conventions.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/select_reuseport.c`
- Purpose: end-to-end functional test for `sk_reuseport` program selection across map types, families, socket types, bind modes, syncookies, and detach behavior.
- Key symbols/config: creates inner reuseport maps (`REUSEPORT_SOCKARRAY`, `SOCKMAP`, `SOCKHASH`) plus an `ARRAY_OF_MAPS` outer map; loads `test_select_reuseport_kern.bpf.o`; drives many scenarios through `do_test()` and validates `result_map`, `linum_map`, `data_check_map`, epoll-selected socket index, and optional sysctls `tcp_syncookies` / `tcp_fastopen`.
- Dependencies/integration: raw libbpf object APIs, socket setup, epoll, network namespaces (`netns_new`), sysctl read/write helpers, `test_select_reuseport_common.h`.
- Risks/study notes: one of the most integration-heavy tests here; failures can come from BPF logic, socket semantics, sysctl state, or namespace setup. `linum_map` is used to report BPF-side failure line numbers.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/send_signal.c`
- Purpose: validates `bpf_send_signal`/`bpf_send_signal_thread` behavior from both tracepoint and perf-event contexts, including local vs remote signaling.
- Key symbols/config: `test_send_signal_common()` forks a child, synchronizes over pipes, optionally raises process priority, attaches either the tracepoint skeleton or `send_signal_perf` to a perf event, then configures BSS fields `signal_thread`, `sig`, `pid`, `target_pid`. Wrapper subtests cover tracepoint/perf/NMI, thread vs process, and remote vs local.
- Dependencies/integration: `test_send_signal_kern.skel.h`, perf_event APIs, signal handlers with/without siginfo, `read_with_timeout()` from `io_helpers.h`.
- Risks/study notes: highly timing-sensitive and environment-sensitive; NMI case may skip when hardware perf is unavailable. Good file for understanding differences between signaling current vs remote tasks.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/send_signal_sched_switch.c`
- Purpose: stress-style sched-switch signal test that creates many threads to generate events and exercises the send-signal program under event loss.
- Key symbols/config: `THREAD_COUNT=100`; `worker()` loops on `usleep(1)`; `serial_test_send_signal_sched_switch()` installs a trivial `SIGUSR1` handler, loads/attaches `test_send_signal_kern`, sets `pid`/`sig`, spawns workers, joins them, and destroys the skeleton.
- Dependencies/integration: same skeleton as `send_signal.c`, pthread churn to create sched-switch activity.
- Risks/study notes: explicitly marked as causing event loss; more of a stress smoke test than a deterministic assertion-heavy regression.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/setget_sockopt.c`
- Purpose: integration test for cgroup sockopt and sockops programs observing/modifying TCP/UDP socket lifecycle, bind device behavior, KTLS state callbacks, and a nonstandard getsockopt path.
- Key symbols/config: creates a fresh netns with loopback/veth setup, joins cgroup `/setget-sockopt-test`, loads `setget_sockopt`, sets RO-data `veth`/`veth_ifindex`, attaches `skops_sockopt` and `socket_post_create`, then runs `test_tcp`, `test_udp`, `test_ktls`, and `test_nonstandard_opt`.
- Dependencies/integration: `cgroup_helpers.h`, `network_helpers.h`, `<linux/tls.h>`, system `ip` commands via `system()`, cgroup attach APIs, socket helpers.
- Risks/study notes: strongly environment-dependent because it shells out to `ip`; KTLS checks assume TLS ULP support. BSS counters reflect many callback sites and are the main assertions.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sha256.c`
- Purpose: deterministic correctness test for internal `libbpf_sha256()` across all input lengths `0..4096`.
- Key symbols/config: generates pseudo-random data from a fixed LCG seed, hashes every prefix, then hashes the concatenated digests and compares against a fixed expected digest-of-digests.
- Dependencies/integration: internal libbpf helper from `bpf/libbpf_internal.h`; no kernel/BPF interaction.
- Risks/study notes: compact but strong regression test for algorithm correctness because it covers many input lengths with one final oracle.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/signal_pending.c`
- Purpose: verifies that long-running `BPF_PROG_TEST_RUN` execution can be interrupted by a pending signal rather than spinning indefinitely.
- Key symbols/config: synthesizes a 4096-insn mostly-noop program, sets `repeat = 0xffffffff`, arms `ITIMER_REAL` for 100 ms, runs the program for both `SOCKET_FILTER` and `FLOW_DISSECTOR`, and asserts `topts.duration <= 500ms`.
- Dependencies/integration: direct program loading via `bpf_test_load_program()`, `setitimer`, `sigaction`.
- Risks/study notes: intentionally coarse-grained timing threshold; it checks responsiveness to pending signals, not a specific errno/retval.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_assign.c`
- Purpose: end-to-end TC ingress redirection test proving `sk_assign` can redirect to a socket by port or rewritten destination address for IPv4/IPv6 and TCP/UDP.
- Key symbols/config: `configure_stack()` creates a new netns, brings up loopback, installs `clsact`, and loads a `tc` BPF filter; `run_test()` connects a client to `CONNECT_PORT`, writes data, and checks the receiving socket’s local port (`CONNECT_PORT` for accepted TCP sockets, `BIND_PORT` for UDP server socket). Test matrix is encoded in `struct test_sk_cfg`.
- Dependencies/integration: external `tc` tool, `network_helpers.h`, namespace syscalls, pinned map at `/sys/fs/bpf/tc/globals/server_map`, and route setup commands.
- Risks/study notes: depends on external `tc` build flavor (`libbpf` vs legacy) to choose object file name; very integration-heavy and sensitive to host tooling and namespace cleanup.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_bypass_prot_mem.c`
- Purpose: tests socket protocol-memory bypass behavior under sysctl and BPF cgroup control for TCP/UDP over IPv4/IPv6.
- Key symbols/config: `test_case` abstracts socket creation and memory accounting; `check_bypass()` creates two sockets, sends enough data to allocate at least `NR_PAGES`, samples protocol memory counters before/after via BPF-collected `*_memory_allocated`, and expects growth only when bypass is disabled. `run_test()` toggles `/proc/sys/net/core/bypass_prot_mem` and later attaches cgroup program `sock_create`.
- Dependencies/integration: `sk_bypass_prot_mem.skel.h`, `network_helpers.h`, cgroup helpers, netns helpers (`make_netns/open_netns/remove_netns`), sysctl writes.
- Risks/study notes: host-memory/accounting behavior is kernel-dependent and asynchronous, especially for UDP receive queues; the test explicitly drains UDP queues to stabilize accounting.
