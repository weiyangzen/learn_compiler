## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xsk.c`
- Purpose: main AF_XDP/XSK selftest harness. It builds packet streams, configures UMEM/XSK sockets, drives TX/RX traffic, swaps XDP programs, and implements many named scenarios such as invalid descriptors, multi-buffer, shared UMEM, metadata, adjust-tail, ring sizing, and busy-poll behavior.
- Important symbols: `xsk_configure_umem()`, `xsk_configure_socket()`, `thread_common_ops()`, `send_pkts()`, `receive_pkts()`, `worker_testapp_validate_{tx,rx}()`, `testapp_validate_traffic()`, and the large family of `testapp_*()` cases. Packet modeling is centered on `struct pkt_stream` and helpers like `pkt_stream_generate_custom()`, `pkt_nb_frags()`, `pkt_generate()`, `is_frag_valid()`, and `is_offset_correct()`.
- Dependencies: libbpf AF_XDP APIs (`xsk_umem__create`, `xsk_socket__create`, ring helpers), BPF skeleton `xsk_xdp_progs.skel.h`, local helpers from `network_helpers.h`, `xsk_xdp_common.h`, and `test_xsk.h`, plus pthreads, `poll()`, `mmap()`, and socket options like `SO_BUSY_POLL`.
- Integration role: orchestrates both interface-local setup and cross-interface validation. It attaches per-test XDP programs/maps, updates `xskmap`, manages fill/completion rings, and validates kernel-reported statistics through `XDP_STATISTICS`.
- Risks: heavy mutable global/test state (`pkts_in_flight`, `barr`, per-test reused `ifobject`/`pkt_stream` pointers) makes ordering and cleanup correctness critical. Multi-fragment and shared-UMEM paths intentionally exercise invalid inputs, so subtle off-by-one or stale-pointer bugs would be easy to mask.
- Study notes: start with `test_init()`/`__test_spec_init()`, then trace `testapp_validate_traffic()` into `__testapp_validate_traffic()`, thread workers, `thread_common_ops()`, and finally the send/receive loops. The bottom-half `testapp_*()` functions are scenario definitions, not independent frameworks.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xsk.h`
- Purpose: shared definitions for the XSK selftest harness, including constants, core structs, helper inlines, and the manifest of available tests.
- Important symbols/config: `enum test_mode`, `struct xsk_socket_info`, `struct xsk_umem_info`, `struct ifobject`, `struct pkt`, `struct pkt_stream`, and `struct test_spec`. Constants like `DEFAULT_PKT_CNT`, `DEFAULT_UMEM_BUFFERS`, `SOCK_RECONF_CTR`, and ring/frame sizes shape most test defaults.
- Dependencies: `<linux/if_xdp.h>`, `<linux/ethtool.h>`, local `xsk.h`, and kselftest macros via `../kselftest.h`.
- Integration role: defines the contract between `test_xsk.c` and the rest of the selftest suite. The static `tests[]` and `ci_skip_tests[]` arrays are the high-level inventory of supported and CI-skipped scenarios.
- Risks: ownership/lifetime is implicit in pointer-heavy structs (`ifobject`, `pkt_stream`, `xsk_socket_info`), so callers must follow the reset/restore conventions carefully. `read_procfs_val()` silently returns `0` on read/open failure, which can blur “missing” vs. “real zero”.
- Study notes: read this file first to understand the test data model and the meaning of each per-interface flag before diving into the large implementation file.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/time_tai.c`
- Purpose: verifies a BPF program can obtain TAI time correctly and that the returned timestamps are non-zero, monotonic, not in the future, and within a 1-second tolerance of user-space `CLOCK_TAI`.
- Important symbols: `ts_to_ns()`, `TAI_THRESHOLD`, `test_time_tai()`. The test recovers two timestamps from `skb.tstamp` and `skb.cb[0..1]`.
- Dependencies: `test_time_tai.skel.h`, `bpf_prog_test_run_opts`, `pkt_v4` from `network_helpers.h`, and `clock_gettime(CLOCK_TAI)`.
- Integration role: a focused verifier/selftest for time helper behavior via synthetic packet execution.
- Risks: timing window is intentionally loose but still host-clock dependent; failures could come from environment time behavior rather than pure logic.
- Study notes: this is a good example of using `bpf_prog_test_run_opts` with a synthetic `__sk_buff` context and validating results through modified context fields.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer.c`
- Purpose: comprehensive BPF timer selftest covering normal execution, async cancel, stress/race conditions, NMI-context interactions, and interrupt-context behavior.
- Important symbols: `timer_stress_runner()`, `run_nmi_test()`, `timer()`, `timer_cancel_async()`, `test_timer()`, and exported entry points like `serial_test_timer_stress_nmi_update()`. Shared state is read from skeleton `.bss`/`.data` fields such as `callback_check`, `err`, `ok`, `test_hits`, `update_hits`, and `cancel_hits`.
- Dependencies: `timer.skel.h`, `timer_failure.skel.h`, `timer_interrupt.skel.h`, pthreads, `perf_event_open`, fork/pipe/waitpid, and `bpf_program__attach_perf_event`.
- Integration role: exercises both syscall-triggered and perf/NMI-triggered timer code paths, plus verifier/attach failure coverage through `RUN_TESTS(timer_failure)`.
- Risks: concurrency-heavy stress loops can expose flakes; the NMI tests depend on perf support and host behavior and intentionally skip on unsupported platforms.
- Study notes: split it mentally into four groups: normal timer semantics, async-cancel semantics, threaded race stress, and perf/NMI/interrupt attach paths.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_crash.c`
- Purpose: regression test for timer-related crash scenarios across two map modes.
- Important symbols: `MODE_ARRAY`, `MODE_HASH`, `test_timer_crash_mode()`, `test_timer_crash()`. The BPF side is parameterized through `skel->bss->pid` and `skel->bss->crash_map`.
- Dependencies: `timer_crash.skel.h`, selftest subtest framework.
- Integration role: runs the same crash-regression scenario twice with different backing map choices.
- Risks: validation is mostly “does not crash / attach / survive brief execution”; there is little semantic checking beyond that.
- Study notes: very small harness; most interesting behavior is in the BPF program, with user space mainly selecting the mode and waiting briefly.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_lockup.c`
- Purpose: reproduces or rules out a timer deadlock/lockup race by running two timer-triggering BPF programs from separate CPU-affined threads.
- Important symbols: `timer_lockup_thread()`, global `cpu`, `timer1_err`, `timer2_err`, `skip`, and `test_timer_lockup()`. The loop exits either on observed errors or after a bounded retry count that marks the test skipped.
- Dependencies: `timer_lockup.skel.h`, `pkt_v4`, pthread affinity APIs, `get_nprocs()`.
- Integration role: stress regression test for concurrent timer behavior on multi-CPU systems.
- Risks: explicitly probabilistic; it may skip if the race cannot be reproduced quickly. Thread creation failure handling is a bit rough (`pthread_exit(&thrds[0])` path is notable).
- Study notes: the key result check is permissive: only `0` or `-EDEADLK` are accepted for each timer error slot.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_mim.c`
- Purpose: tests timers inside map-in-map setups and verifies both allowed and rejected configurations.
- Important symbols: `timer_mim()`, `serial_test_timer_mim()`. It checks a running counter in `.bss->cnt`, validates `err`/`ok`, then deletes an inner map from `outer_arr` and ensures callbacks stop.
- Dependencies: `timer_mim.skel.h`, `timer_mim_reject.skel.h`, libbpf print suppression for the reject case.
- Integration role: covers both verifier rejection and runtime lifetime semantics when inner maps containing timers are removed.
- Risks: timing-based polling (`usleep(200)` loops) assumes callbacks fire promptly enough to show progress and later quiescence.
- Study notes: the explicit `close(bpf_map__fd(timer_skel->maps.inner_htab))` before deleting from `outer_arr` is part of the lifetime test, not incidental cleanup.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_start_deadlock.c`
- Purpose: regression test ensuring a timer-start path no longer deadlocks the kernel.
- Important symbols: `test_timer_start_deadlock()`, `skel->progs.start_timer`, `skel->bss->tp_called`.
- Dependencies: `timer_start_deadlock.skel.h`, `bpf_prog_test_run_opts`.
- Integration role: very direct “run the program; if kernel deadlocks this never returns” guardrail.
- Risks: mostly liveness-based; absence of a hang is the main signal.
- Study notes: this is intentionally minimal. The assertion on `tp_called` gives one positive proof that the traced path executed.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_start_delete_race.c`
- Purpose: stresses a race between `bpf_timer_start()` and map element deletion that could lead to use-after-free.
- Important symbols: `ITERATIONS`, `struct ctx`, `start_timer_thread()`, `delete_elem_thread()`, `test_timer_start_delete_race()`. Coordination is via volatile `start`/`stop` flags and a shared `errors` counter.
- Dependencies: `timer_start_delete_race.skel.h`, pthreads, CPU affinity.
- Integration role: user-space stress harness intended to trigger kernel-side KASAN/UAF detection or a crash if the race still exists.
- Risks: race reproduction is timing-sensitive; the test only directly asserts no immediate thread-side errors. The main bug signal is external kernel detection.
- Study notes: thread pinning to CPU 0 and 1 is deliberate to maximize interleaving of the two competing operations.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/token.c`
- Purpose: large integration test for BPF token delegation through bpffs, especially from user namespaces, covering command/map/prog/BTF permissions, object loading, freplace, implicit token discovery, token info, and kallsyms visibility.
- Important symbols: namespace/mount helpers (`create_and_enter_userns()`, `create_bpffs_fd()`, `materialize_bpffs_fd()`), FD passing (`sendfd()`, `recvfd()`), process split (`child()`, `parent()`, `subtest_userns()`), and many subtests like `userns_map_create()`, `userns_prog_load()`, `userns_obj_priv_prog()`, `userns_obj_priv_implicit_token()`, `userns_bpf_token_info()`.
- Dependencies: raw mount/fs syscalls (`fsopen`, `fsconfig`, `fsmount`, `move_mount`), capability helpers, sysctl helpers, libbpf object APIs, several skeletons (`priv_map`, `priv_prog`, `dummy_st_ops_success`, `token_kallsyms`, `token_lsm`, `priv_freplace_prog`).
- Integration role: end-to-end coverage of delegated BPF authority and libbpf token plumbing, including explicit token FDs, token paths, auto-discovery through `/sys/fs/bpf`, and LSM-mediated denial cases.
- Risks: highly environment-sensitive. It depends on user namespaces, mount namespaces, bpffs support, sysctl mutability, capabilities, and potentially kallsyms visibility. Cleanup/order bugs would be easy because of many FDs, env vars, and child processes.
- Study notes: first understand the child/parent handshake around bpffs delegation. Most subtests then reuse that scaffold to assert specific permission combinations.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tp_attach_query.c`
- Purpose: validates tracepoint BPF attachment query semantics through perf events, including positive enumeration and negative ioctl cases.
- Important symbols: `serial_test_tp_attach_query()`, `perf_event_query_bpf`, `saved_prog_ids[]`, and the sequence of `PERF_EVENT_IOC_SET_BPF` / `PERF_EVENT_IOC_QUERY_BPF` ioctls.
- Dependencies: raw tracepoint ID file under tracing/debugfs, `bpf_prog_test_load()`, perf event syscalls/ioctls.
- Integration role: covers kernel bookkeeping for multiple programs attached to the same tracepoint perf event.
- Risks: relies on tracing filesystem layout and direct perf ioctls; error cleanup uses fallthrough labels and is easy to misread.
- Study notes: the test intentionally mixes “count only”, “full ID list”, invalid pointer, and undersized buffer queries.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tp_btf_nullable.c`
- Purpose: wrapper entry point for BTF tracepoint nullable tests.
- Important symbols: `test_tp_btf_nullable()`, `env.has_testmod`, `RUN_TESTS(test_tp_btf_nullable)`.
- Dependencies: `test_tp_btf_nullable.skel.h` via generated `RUN_TESTS`, and the presence of `bpf_testmod`.
- Integration role: gates the underlying autogenerated per-program tests on module availability.
- Risks: none beyond dependency on `env.has_testmod`.
- Study notes: all meaningful logic is delegated to the generated test set and environment gate.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trace_ext.c`
- Purpose: tests extension/freplace plus tracing layering: a base classifier program is replaced by an extension program, and that extension is then observed by fentry/fexit tracing.
- Important symbols: `test_trace_ext()`, `test_pkt_md_access`, `test_trace_ext`, `test_trace_ext_tracing`, and BSS counters `ext_called`, `fentry_called`, `fexit_called`.
- Dependencies: three skeletons, `pkt_v4`, `bpf_program__set_attach_target()`, and test-run support.
- Integration role: validates that freplace targets can themselves be traced and that call counts line up across base/extension/tracing layers.
- Risks: attach-target ordering matters; a wrong target FD or load order would invalidate the test.
- Study notes: follow the staged pipeline: load base program, open extension and set target, load tracing and set fentry/fexit targets to the extension.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trace_printk.c`
- Purpose: verifies `bpf_trace_printk` behavior, including mutable rodata format string handling, UTF-8 output, invalid format-spec rejection, and actual trace-pipe emission.
- Important symbols: `SEARCHMSG`, `SEARCHMSG_UTF8`, `trace_pipe_cb()`, `serial_test_trace_printk()`, and BSS fields like `trace_printk_ran`, `trace_printk_ret`, `trace_printk_invalid_spec_ret`.
- Dependencies: `trace_printk.lskel.h` and `read_trace_pipe_iter()`.
- Integration role: couples BPF-side helper execution counts with user-space trace buffer scanning.
- Risks: trace pipe is global shared kernel state; stray lines could in principle interfere, though the callback filters by substrings.
- Study notes: the test mutates `skel->rodata->fmt[0]` before load, showing that local skeleton rodata remains writable until load time.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trace_vprintk.c`
- Purpose: companion test for variadic trace printing (`bpf_trace_vprintk`-style behavior), checking successful output and null-data failure handling.
- Important symbols: `SEARCHMSG`, `trace_pipe_cb()`, `serial_test_trace_vprintk()`, and BSS fields `trace_vprintk_ran`, `trace_vprintk_ret`, `null_data_vprintk_ret`.
- Dependencies: `trace_vprintk.lskel.h`, `read_trace_pipe_iter()`.
- Integration role: validates both helper return values and trace pipe contents for formatted multi-argument output.
- Risks: same shared trace buffer caveat as `trace_printk.c`.
- Study notes: simpler than `trace_printk.c`; it is mostly a straight attach, sleep, detach, and scan flow.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tracing_failure.c`
- Purpose: negative-test harness for tracing attach/load failures and verifier/log-message expectations.
- Important symbols: `test_bpf_spin_lock()`, `test_tracing_fail_prog()`, `test_tracing_deny()`, `test_fexit_noreturns()`.
- Dependencies: `tracing_failure.skel.h`, `libbpf_find_vmlinux_btf_id()`, per-program verifier log buffers.
- Integration role: ensures kernel/libbpf reject invalid tracing usages and emit expected diagnostics.
- Risks: string-match assertions on log text can be brittle if kernel wording changes.
- Study notes: there are two styles here: attach-time failure (`test_bpf_spin_lock`) and load-time verifier/log failure (`test_tracing_fail_prog`).

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tracing_struct.c`
- Purpose: validates tracing ABI handling for struct and union arguments, including many-argument cases and register decomposition.
- Important symbols: `test_struct_args()`, `test_struct_many_args()`, `test_union_args()`, and a large set of BSS capture slots like `t1_a_a`, `t7_f_b`, `ut2_b_a`.
- Dependencies: `tracing_struct.skel.h`, `tracing_struct_many_args.skel.h`, `trigger_module_test_read()`.
- Integration role: exercises how traced kernel/module functions pass structured arguments into BPF-visible contexts.
- Risks: tightly coupled to the corresponding BPF programs and the test module ABI; if either changes, many fixed-value assertions break.
- Study notes: each numbered `tN_*` group corresponds to a distinct target prototype/layout scenario.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trampoline_count.c`
- Purpose: verifies the kernel-enforced maximum number of trampoline links and the error code for one-extra attachment.
- Important symbols: `load_prog()`, `test_trampoline_count()`, `get_bpf_max_tramp_links()`, expected `-E2BIG`.
- Dependencies: raw object loading from `test_trampoline_count.bpf.o`, generic `bpf_program__attach()`, and module trigger `trigger_module_test_read()`.
- Integration role: coverage for trampoline link capacity accounting.
- Risks: none beyond depending on correct kernel limit reporting.
- Study notes: the test intentionally loads many separate objects so each attachment consumes a distinct trampoline slot.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/type_cast.c`
- Purpose: checks typed kernel-context casting behavior for XDP and TC programs, plus negative verifier cases.
- Important symbols: `test_xdp()`, `test_tc()`, `test_negative()`, and negative program names `untrusted_ptr`, `kctx_u64`.
- Dependencies: `type_cast.skel.h`, `pkt_v4`, `bpf_prog_test_run_opts`.
- Integration role: validates both runtime field access results (`ifindex`, device name, skb lengths) and verifier rejection of unsafe casts.
- Risks: the XDP test assumes loopback naming (`"lo"`) and ifindex `1`, so it is intentionally tied to the synthetic test context.
- Study notes: the pattern of opening the same skeleton and selectively enabling one program via `bpf_program__set_autoload()` is the core mechanism.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/udp_limit.c`
- Purpose: verifies a cgroup BPF policy that limits each cgroup to one UDP socket at a time.
- Important symbols: `test_udp_limit()`, `test__join_cgroup("/udp_limit")`, `skel->links.sock`, `skel->links.sock_release`, and BSS counters `invocations` / `in_use`.
- Dependencies: `udp_limit.skel.h`, cgroup attach APIs, standard UDP socket syscalls.
- Integration role: end-to-end behavioral test of cgroup socket-create and socket-release hooks.
- Risks: simple but stateful; failing to close fds would change later assertions.
- Study notes: the assertion on `invocations == 4` is effectively the behavioral trace for the open/fail/close/reopen sequence.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uninit_stack.c`
- Purpose: wrapper to run the generated `uninit_stack` test suite.
- Important symbols: `test_uninit_stack()`, `RUN_TESTS(uninit_stack)`.
- Dependencies: `uninit_stack.skel.h` through generated test machinery.
- Integration role: only dispatches to underlying per-program tests.
- Risks: no extra logic here.
- Study notes: user-space content is trivial; the interesting verifier/runtime cases live in the BPF side.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/unpriv_bpf_disabled.c`
- Purpose: tests kernel behavior when `unprivileged_bpf_disabled` is enabled, separating still-allowed interactions with already-pinned/attached objects from operations that must fail without privilege.
- Important symbols: `test_unpriv_bpf_disabled_positive()`, `test_unpriv_bpf_disabled_negative()`, `process_ringbuf()`, `process_perfbuf()`, `ALL_CAPS`, `PINPATH`, and `NUM_MAPS`.
- Dependencies: `test_unpriv_bpf_disabled.skel.h`, capability helpers, sysctl helpers, perf/ring buffer APIs, BTF APIs, perf event syscalls.
- Integration role: broad policy regression for unprivileged users after privileged setup has created maps, links, perf buffers, and pinned objects.
- Risks: modifies global sysctls and requires cleanup. Test meaning depends on the kernel distinction between “use existing object” and “create/query privileged object”.
- Study notes: the positive path runs after privileged setup/attach, then drops effective caps; the negative path probes the syscall surface expected to return `-EPERM`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe.c`
- Purpose: tests classic uprobe/uretprobe attachment, symbol-version disambiguation in shared libraries, and x86_64 register/IP rewriting by uprobes.
- Important symbols: `urand_spawn()`, `test_uprobe_attach()`, `regs_common()`, `regs_ip()`, and assembly helpers `uprobe_regs_change_trigger()` / `uprobe_regs_change()`.
- Dependencies: `test_uprobe.skel.h`, local `urandom_read` and `liburandom_read.so`, x86_64 `pt_regs`.
- Integration role: covers both normal attach behavior and architecture-specific register manipulation semantics exposed to BPF.
- Risks: shared-library symbol resolution is intentionally subtle because of versioned `urandlib_api` exports; x86-specific paths are architecture-gated.
- Study notes: the manual attach case demonstrates why exact symbol version strings matter when multiple dynamic symbols share a base name.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_autoattach.c`
- Purpose: validates skeleton auto-attach for uprobes/uretprobes on both local functions and shared-library symbols.
- Important symbols: `autoattach_trigger_func()`, `test_uprobe_autoattach()`, BSS fields `uprobe_byname_*`, `uretprobe_byname_*`, and captured argument array `a[]`.
- Dependencies: `test_uprobe_autoattach.skel.h`, libc `fopen("/dev/null")`.
- Integration role: regression for libbpf auto-attach metadata and argument capture conventions across register-argument counts.
- Risks: some assertions are ABI-dependent and therefore guarded by `FUNC_REG_ARG_CNT`.
- Study notes: one function call triggers both the local-function probes and the shared-library probes via `fopen()`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_multi_test.c`
- Purpose: extensive coverage for uprobe multi-attach APIs, pid filtering, session mode, consumer interactions, USDT-over-uprobe attach, verifier tests, and attach/detach benchmarks.
- Important symbols: trigger functions `uprobe_multi_func_{1,2,3}()`, child/thread orchestration (`spawn_child*`, `kick_child()`), core validators `uprobe_multi_test_run()`, `__test_attach_api()`, `__test_link_api()`, consumer stress helpers, and session/cookie test entry points.
- Dependencies: many skeletons (`uprobe_multi`, `bench`, `usdt`, `consumers`, `pid_filter`, `session*`, `verifier`), ELF symbol resolution helpers, `../sdt.h`, pthreads, fork/clone.
- Integration role: this is the main user-space exerciser for the newer multi-uprobe APIs and semantics, including mixed entry/return/session consumers on shared kernel uprobe state.
- Risks: very stateful and concurrency-heavy. Some subtests depend on precise symbol offsets, trap/ref-counter error behavior, or timing around child coordination.
- Study notes: separate the file into themes: attach API coverage, raw `bpf_link_create` coverage, consumer-state matrix testing, pid-filter scenarios, session/cookie semantics, then benchmarks.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_syscall.c`
- Purpose: x86_64-focused regression suite for uprobe/uretprobe syscall-backed implementation details, including register fidelity, optimized uprobes/USDTs, shadow stack compatibility, attach/detach races, and explicit error syscalls.
- Important symbols: assembly helpers `uprobe_regs_trigger()`, `uprobe_regs()`, `uretprobe_syscall_call*()`, optimized-probe helpers `find_uprobes_trampoline()`, `find_nop5()`, attach-check helpers `check_attach()`/`check_detach()`, race workers `worker_trigger()`/`worker_attach()`, and subtests like `test_uprobe_multi()`, `test_uprobe_session()`, `test_uprobe_usdt()`.
- Dependencies: `uprobe_syscall.skel.h`, `uprobe_syscall_executed.skel.h`, x86 register layout, `usdt.h`, raw `__NR_uprobe`/`__NR_uretprobe`, optional shadow-stack `arch_prctl`.
- Integration role: validates low-level kernel mechanics around optimized uprobes, trampoline patching, return-probe behavior, and the new syscall interface semantics.
- Risks: highly architecture- and kernel-feature-specific. It assumes x86_64, may skip shadow stack tests, and the race test is intentionally stress-based.
- Study notes: this file is best read in layers: register semantics, optimized attach behavior, shadow-stack compatibility, race coverage, then misc syscall/error handling.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uretprobe_stack.c`
- Purpose: verifies user stack traces captured from entry and return uprobes across a controlled nested call chain and a USDT point.
- Important symbols: `target_{1..4}()`, linker section boundary symbols `__start_/__stop_...`, `struct range`, `validate_stack()`, and `test_uretprobe_stack()`.
- Dependencies: `uretprobe_stack.skel.h`, `../sdt.h`, linker-generated section symbols.
- Integration role: compares recorded IP stacks in BPF `.bss` against known address ranges of test functions and the caller section.
- Risks: depends on function placement staying within dedicated sections and on stack unwinding fidelity.
- Study notes: stack expectations are checked in reverse order because the deepest frame is the most recent stack entry.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/usdt.c`
- Purpose: broad USDT test suite covering basic argument decoding, cookies, auto-attach, optimized attach sites, many inlined call sites/spec deduplication, SIB-addressing decoding on x86, and tracing into the external `urandom_read` binaries.
- Important symbols: `trigger_func()`, `subtest_basic_usdt()`, `subtest_optimized_attach()`, `subtest_multispec_usdt()`, `subtest_urandom_usdt()`, semaphore globals in `.probes`, and x86-specific `trigger_sib_spec()`.
- Dependencies: `test_usdt.skel.h`, `test_urandom_usdt.skel.h`, `../sdt.h`, local `urandom_read` and `liburandom_read.so`.
- Integration role: main end-to-end USDT attachment/decoding regression suite, including libbpf handling of multiple call sites and implicit semaphore-based enablement.
- Risks: heavily toolchain- and architecture-sensitive. Comments explicitly note different behavior on arm64/clang for multispec cases.
- Study notes: the most useful reading order is basic attach/cookies, then optimized attach, then multispec scaling/dedup behavior, then external-binary USDT coverage.
