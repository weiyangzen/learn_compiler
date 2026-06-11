## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_tcp_skb.c`
- Purpose: drives four TCP client/server placement and close-order scenarios around a test cgroup to validate `cgroup_skb/{egress,ingress}` programs observe expected handshake/teardown packets. Key helpers are `install_filters()`, `talk_to_cgroup()`, `talk_to_outside()`, `close_connection()`, and `test_cgroup_tcp_skb()`.
- Dependencies/integration: uses `cgroup_tcp_skb.skel.h`, `cgroup_helpers.h`, `network_helpers.h`, and shared BSS state such as `g_sock_port`, `g_packet_count`, `g_unexpected`, `g_sock_state`. Risks/study notes: timing-sensitive polling with `usleep()` and packet counters can be flaky; assertions encode TCP state expectations (`CLOSED`, `TIME_WAIT`) for each attach-program combination.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_v1v2.c`
- Purpose: verifies a cgroup connect hook drops IPv4 connections both in plain cgroup-v2 mode and in a mixed cgroup-v1/v2 setup using classid. `run_test()` loads `connect4_dropper`, attaches `connect_v4_dropper`, optionally joins classid, and expects `connect_to_fd_opts()` to fail with `EPERM`.
- Dependencies/integration: depends on `connect4_dropper.skel.h`, `cgroup_helpers.h`, `network_helpers.h`; `test_cgroup_v1v2()` first proves baseline connectivity without BPF, then repeats under policy. Risks/study notes: strong dependence on environment support for classid setup and exact `EPERM` behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_xattr.c`
- Purpose: exercises cgroup xattr helpers in two ways: `RUN_TESTS(cgroup_read_xattr)` and a manual `test_read_cgroup_xattr()` that creates parent/child cgroups with distinct xattrs and triggers a BPF check by opening `TMP_FILE`.
- Dependencies/integration: uses `read_cgroupfs_xattr.skel.h`, `cgroup_read_xattr.skel.h`, and helper APIs `set_cgroup_xattr()`, `test__join_cgroup()`. Risks/study notes: relies on filesystem/xattr support and BPF-side matching through BSS flags `found_value_a`/`found_value_b`; cleanup removes temp file and cgroup FDs only.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgrp_kfunc.c`
- Purpose: validates cgroup kfunc success and failure paths. `run_success_test()` attaches named programs from `cgrp_kfunc_success` and uses cgroup create/remove as trigger; `test_cgrp_from_id_ns()` additionally checks cgroup namespace behavior with `fork()`, `unshare(CLONE_NEWCGROUP)`, and `bpf_prog_test_run_opts()`.
- Dependencies/integration: depends on `cgrp_kfunc_success.skel.h`, `cgrp_kfunc_failure.skel.h`, libbpf program lookup/attach, and cgroup helpers. Risks/study notes: namespace test has multiple moving parts (`pipe`, child exit, delayed cgroup cleanup); the success matrix is driven by `success_tests[]`, so program-name stability matters.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgrp_local_storage.c`
- Purpose: broad selftest harness for cgroup local storage across cgroup v2 and classid-backed cgroup v1. Covers map CRUD (`test_tp_btf()`), cgroup attach storage mutation via sockets (`test_attach_cgroup()`), recursion safety, load-negative cases, sleepable iter/fexit flows, and RCU-lock-related acceptance/rejection.
- Dependencies/integration: uses five skeletons (`cgrp_ls_tp_btf`, `cgrp_ls_recursion`, `cgrp_ls_attach_cgroup`, `cgrp_ls_negative`, `cgrp_ls_sleepable`) plus network/cgroup helpers. Risks/study notes: many tests depend on correct global mode setup via `is_cgroup1`/`target_hid`; coverage is rich but timing and environment assumptions span sockets, iterators, tracepoints, and cgroup-v1 classid plumbing.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/check_mtu.c`
- Purpose: validates `bpf_check_mtu`-style behavior for XDP and TC programs, both attached and `bpf_prog_test_run_opts()`-driven. `test_check_mtu_xdp_attach()` inspects `bpf_link_info`; `test_check_mtu_xdp()` and `test_check_mtu_tc()` preload rodata constants and verify BSS MTU capture.
- Dependencies/integration: uses `test_check_mtu.skel.h`, packet fixtures from `network_helpers.h`, and direct sysfs read of `/sys/class/net/lo/mtu`. Risks/study notes: mutates loopback MTU temporarily in `test_chk_segs_flag()`, assumes ifindex `1` for `lo`, and depends on helper/kernel support for XDP/TC test execution.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/clone_attach_btf_id.c`
- Purpose: checks that `bpf_program__clone()` honors caller-provided `attach_btf_id` overrides. It prepares one skeleton object, clones once with default resolution from section name and once with explicit `bpf_prog_load_opts.attach_btf_id`, then confirms via `bpf_prog_get_info_by_fd()`.
- Dependencies/integration: depends on `clone_attach_btf_id.skel.h` and `libbpf_find_vmlinux_btf_id()` lookups for `bpf_fentry_test1/2`. Risks/study notes: narrowly focused on libbpf clone/load semantics; relies on target functions existing in kernel BTF.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cls_redirect.c`
- Purpose: constructs encapsulated GUE-like packets for IPv4/IPv6 and TCP/UDP, then verifies a TC redirect/decap program either decapsulates or forwards based on connection knowledge and hop count. Shared logic lives in `build_input()`, `test_cls_redirect_common()`, and `tests[]`.
- Dependencies/integration: uses connection setup helpers from `network_helpers.h`, packet/header structs from `progs/test_cls_redirect.h`, and three implementations (`inlined`, `subprogs`, `dynptr`) via separate skeletons. Risks/study notes: packet synthesis is precise and easy to misread; success is inferred from output-size shrinkage, so this is sensitive to program output contract.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/compute_live_registers.c`
- Purpose: thin wrapper that delegates entirely to generated subtests with `RUN_TESTS(compute_live_registers)`.
- Dependencies/integration: only includes `compute_live_registers.skel.h` and `test_progs.h`. Risks/study notes: no local orchestration logic here; behavior is entirely in the generated BPF-side test suite.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/connect_force_port.c`
- Purpose: tests cgroup connect/getsockname/getpeername hooks that force or rewrite ports for IPv4 and IPv6. `run_test()` opens raw `.bpf.o` files, patches `.bss` initial port, attaches three programs, connects, and verifies socket/local peer ports with `verify_ports()`.
- Dependencies/integration: uses `cgroup_helpers.h`, `network_helpers.h`, and direct libbpf object APIs instead of a skeleton. Risks/study notes: the `type` argument is passed through the top-level but unused in `run_test()`, so coverage currently depends on `connect_to_fd()` behavior rather than type-specific branching in this file.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/connect_ping.c`
- Purpose: validates cgroup connect hooks for ping sockets (`SOCK_DGRAM` + `IPPROTO_ICMP/ICMPV6`), checking per-family invocation counts and optional forced bind addresses via BSS `do_bind`.
- Dependencies/integration: sets up isolated net/mount namespaces, remounts `/sys`, mounts `sysfs` and `bpffs`, configures loopback addresses, then attaches `connect_v4_prog` and `connect_v6_prog` from `connect_ping.skel.h`. Risks/study notes: highly environment-sensitive due to namespace, mount, sysctl, and `ip` command dependencies; `subtest()` trusts BPF-updated BSS counters and resulting `getsockname()` state.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_autosize.c`
- Purpose: synthesizes a custom “kernel BTF” with 32-bit pointer size, loads `test_core_autosize` against it, and validates CO-RE autosizing/downsizing/probed field access through `.bss` output; then reloads with `handle_signed` enabled and expects load failure.
- Dependencies/integration: uses low-level `btf__add_*` APIs, temporary BTF file emission, direct `.bss` map lookup, and `test_core_autosize.skel.h`. Risks/study notes: tightly coupled to exact test struct layout and expected constants; useful for studying user-space construction of synthetic BTF inputs for CO-RE tests.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_extern.c`
- Purpose: table-driven verifier for CO-RE extern/kconfig handling. Each `test_case` supplies synthetic `.kconfig` text, expected decoded values in `test_core_extern__data`, and whether load should fail.
- Dependencies/integration: uses `test_core_extern.skel.h`, `uname()`-derived kernel version, and repeated open/load/attach cycles with `bpf_object_open_opts.kconfig`. Risks/study notes: coverage spans tristate/bool/string/integer parsing edge cases; validation compares raw 64-bit slots, so struct layout consistency is essential.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_kern.c`
- Purpose: smoke-tests a lightweight skeleton (`.lskel`) CO-RE program by opening/loading, attaching `core_relo_proto`, triggering tracepoints with `usleep(1)`, and checking three `proto_out[]` booleans.
- Dependencies/integration: depends on `core_kern.lskel.h` only. Risks/study notes: minimal harness; all semantics live in the BPF program and generated lightweight skeleton interface.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_kern_overflow.c`
- Purpose: negative load test ensuring `core_kern_overflow_lskel__open_and_load()` fails and returns `NULL`.
- Dependencies/integration: uses `core_kern_overflow.lskel.h`. Risks/study notes: intentionally tiny; this asserts loader-side rejection only, with no finer-grained reason surfaced here.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_read_macros.c`
- Purpose: validates kernel/user `BPF_CORE_READ`-style access patterns using matching “real” and `___shuffled` callback-head structs. It seeds kernel-side and user-side input pointers/functions, attaches, triggers once, and checks four output addresses.
- Dependencies/integration: depends on `test_core_read_macros.skel.h` and BSS fields for input/output transfer. Risks/study notes: comments explain the fake `___shuffled` flavor convention; this is a good study file for how selftests bridge BPF CO-RE struct flavors with user-space memory layout.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_reloc.c`
- Purpose: main CO-RE relocation test matrix. It defines a large declarative `test_cases[]` catalog covering kernel/module/flavors/nesting/arrays/primitives/modifiers/bitfields/size/type-based/type-id/enum relocation scenarios, then `run_core_reloc_tests()` opens target object files, optionally runs `bpftool gen min_core_btf`, attaches tracepoints, triggers execution, and compares output bytes.
- Dependencies/integration: heavy use of `progs/core_reloc_types.h`, `bpf_testmod`, raw `.bss` mmap, local/target BTF parsing via `btf__parse()`, and helper setup callbacks like `setup_type_id_case_success()`. Risks/study notes: central ABI-oriented test harness with many failure-mode expectations; output validation is bytewise, so struct packing and test fixture definitions are the core artifact to study.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_reloc_raw.c`
- Purpose: direct-syscall negative test for CO-RE relocations that libbpf would normally sanitize earlier. It builds raw BTF, raw instructions, func info, and a bad `bpf_core_relo` pointing to nonexistent type ID `100500`, then expects verifier rejection.
- Dependencies/integration: uses `bpf_btf_load()`, `sys_bpf_prog_load()`, internal libbpf headers, and explicit verifier logs. Risks/study notes: useful for studying raw `union bpf_attr` fields for `prog_btf_fd`, `func_info`, and `core_relos`; the test assertion is substring-based on verifier output.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_retro.c`
- Purpose: small retroactive CO-RE test: load/attach skeleton, store expected TGID in `exp_tgid_map`, trigger once, read result from `results`, and assert the BPF side found the current PID.
- Dependencies/integration: uses `test_core_retro.skel.h` and direct map update/lookup helpers. Risks/study notes: straightforward harness; the interesting behavior is entirely in the BPF program’s retroactive lookup logic.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cpu_mask.c`
- Purpose: parser unit test for `parse_cpu_mask_str()` from libbpf internals. `validate_mask()` checks parsed boolean arrays against expected bit strings across valid and invalid mask strings.
- Dependencies/integration: includes `bpf/libbpf_internal.h` for the parser and only uses local user-space assertions. Risks/study notes: pure userspace test, good for understanding supported CPU mask grammar and rejection cases.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cpumask.c`
- Purpose: runs many cpumask kfunc/selftest scenarios by selecting one program name from `cpumask_success.skel.h`, attaching it, forking/waiting once as trigger, and asserting `bss->err` remains zero; failure cases are delegated to `RUN_TESTS(cpumask_failure)`.
- Dependencies/integration: uses libbpf possible-CPU count and program lookup by name. Risks/study notes: program-name-driven matrix means this file is mostly orchestration; semantic coverage lives in the BPF programs named in `cpumask_success_testcases[]`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/crypto_sanity.c`
- Purpose: validates skb crypto helpers by comparing BPF-encrypted/decrypted UDP payload handling against Linux AF_ALG `ecb(aes)` results. It configures a netns, sets up AF_ALG state, runs a setup program, attaches TC egress encrypt/decrypt filters, sends traffic, and compares `skel->bss->dst` against AF_ALG output.
- Dependencies/integration: uses `crypto_sanity.skel.h`, `crypto_basic.skel.h`, `network_helpers.h`, AF_ALG sockets, and TC hook APIs. Risks/study notes: depends on kernel crypto support, AF_ALG availability, and namespace tooling; side effects are carefully unwound but failures mid-sequence can leave partial state until cleanup.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ctx_rewrite.c`
- Purpose: meta-test for verifier context-access rewriting. It generates tiny BPF programs with `LDX`, `STX`, or `ST` against specific context offsets, disassembles the translated program, and pattern-matches it against architecture-aware expectations in `test_cases[]`.
- Dependencies/integration: uses vmlinux BTF for symbolic field offsets, regex-based pattern parsing, `get_xlated_program()`, and `disasm_insn()`. Risks/study notes: this is one of the more intricate userspace harnesses; understanding `match_pattern()` and field-offset resolution is key, and failures are debugged with side-by-side disassembly/pattern output.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/custom_sec_handlers.c`
- Purpose: exercises libbpf custom section handler registration, setup, preload, and auto-attach hooks. Constructor/destructor functions register/unregister handlers, and `test_custom_sec_handlers()` temporarily overrides `kprobe+` and fallback handlers, then validates inferred program types, autoload flags, auto-attach behavior, and callback side effects.
- Dependencies/integration: built around `libbpf_register_prog_handler()`, per-handler cookies, and `test_custom_sec_handlers.skel.h`. Risks/study notes: global handler registration affects libbpf process-wide behavior during the test, so correct cleanup is essential.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/d_path.c`
- Purpose: validates `bpf_d_path` helper behavior on `fstat` and close paths across pipes, sockets, procfs, device files, deleted files, and directories. `trigger_fstat_events()` captures expected `/proc/<pid>/fd/<n>` symlink targets, triggers BPF hooks, then `test_d_path_basic()` compares returned paths and lengths.
- Dependencies/integration: uses three skeletons for positive and negative cases, custom `syscall_close()` via `close_range`, and per-file arrays in BSS. Risks/study notes: path comparisons depend on kernel `d_path` formatting, including deleted-file suffixes; helper-verifier negative cases only assert load failure.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/decap_sanity.c`
- Purpose: simple TC egress sanity test for decapsulation/checksum adjustment. It creates a netns, attaches `decap_sanity` on loopback egress, sends one IPv6 UDP packet, then checks checksum-state booleans in BSS.
- Dependencies/integration: depends on `decap_sanity.skel.h`, `network_helpers.h`, netns setup, and TC hook APIs. Risks/study notes: narrow positive-path coverage; useful mainly as a checksum-state regression check.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/deny_namespace.c`
- Purpose: tests a BPF policy that denies unprivileged user namespace creation. It first proves unprivileged creation succeeds without BPF, then attaches `test_deny_namespace` and verifies `create_user_ns()` succeeds with `CAP_SYS_ADMIN` but returns `EPERM` without it.
- Dependencies/integration: uses `cap_helpers.h`, `sched.h`, and `test_deny_namespace.skel.h`. Risks/study notes: capability flipping is process-local and must be restored; behavior is Linux-policy-sensitive and assumes `unshare(CLONE_NEWUSER)` is otherwise allowed.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dmabuf_iter.c`
- Purpose: validates a DMA-BUF iterator program over both `udmabuf` and system DMA-heap allocations. It creates named test buffers, inserts names into a hash map, attaches the iterator skeleton, and checks stream semantics, full enumeration, large-volume output, and open-coded iteration via a direct program run.
- Dependencies/integration: uses `dmabuf_iter.skel.h`, `/dev/udmabuf`, `/dev/dma_heap/system`, DMA-BUF naming ioctls, and iterator FDs created from BPF links. Risks/study notes: strongly dependent on kernel/device availability; `FIELD_COUNT`-based parsing assumes iterator text format stays stable.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dummy_st_ops.c`
- Purpose: exercises dummy struct-ops-like programs via `bpf_prog_test_run_opts()` rather than actual struct ops attach. Covers unsupported attach rejection, return value propagation, pointer argument mutation plus fentry tracing, multiple-argument marshalling, sleepable execution, and nullability rejection.
- Dependencies/integration: uses `dummy_st_ops_success.skel.h`, `dummy_st_ops_fail.skel.h`, and `trace_dummy_st_ops.skel.h`. Risks/study notes: ABI contract is encoded in the `__u64 args[]` layout and `struct bpf_dummy_ops_state`; good reference for test-run invocation of BPF callbacks with synthetic arguments.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dynptr.c`
- Purpose: dispatcher for a broad dynptr success/failure suite. `verify_success()` selectively autoloads one named program from `dynptr_success`, sets up user data/BSS expectations, and triggers it through one of four harness styles: sleepable attach, SKB test-run, tracepoint+auxiliary skb trigger, or XDP test-run.
- Dependencies/integration: uses `dynptr_success.skel.h`, `dynptr_fail.skel.h`, packet fixtures, and dynamic setup selection via `success_tests[]`. Risks/study notes: wide coverage but orchestration is trigger-heavy; page-size-specific logic for XDP input size and user-pointer tests make environment details matter.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/empty_skb.c`
- Purpose: regression tests for handling empty or near-empty SKBs in redirect and adjust-room paths. It creates a netns with `veth` and `ipip`, loads one skeleton, and runs every program in the object against a matrix of `data_size_in`, ether types, interface targets, and expected errors/returns.
- Dependencies/integration: uses `empty_skb.skel.h`, netns setup via `ip`, `if_nametoindex()`, and `bpf_prog_test_run_opts()`. Risks/study notes: expectations differ between LWT and TC programs, with TC allowed to “succeed” for some short frames; the loop depends on program names/sections to classify semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/enable_stats.c`
- Purpose: verifies `bpf_enable_stats(BPF_STATS_RUN_TIME)` causes runtime stats to populate for an attached program. It loads/attaches/detaches once, then reads `bpf_prog_info.run_time_ns` and `run_cnt`.
- Dependencies/integration: uses `test_enable_stats.skel.h` and `bpf_prog_get_info_by_fd()`. Risks/study notes: tiny test, but it assumes one attach/detach cycle is enough to accumulate nonzero runtime.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/endian.c`
- Purpose: checks BPF endian conversion for runtime inputs and constants. It writes `in16/in32/in64` into BSS, attaches once, then asserts swapped outputs and constant-folded outputs match predefined expected values.
- Dependencies/integration: uses `test_endian.skel.h`. Risks/study notes: simple but precise constant test; failures directly indicate byte-swap codegen or helper macro regressions.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/exceptions.c`
- Purpose: comprehensive exception-handling test harness. It runs a large success matrix via `bpf_prog_test_run_opts()`, a failure suite via `RUN_TESTS(exceptions_fail)`, assertion-focused tests via `RUN_TESTS(exceptions_assert)`, and many extension/fentry/fexit/fmod_ret compatibility checks through the `RUN_EXT` macro.
- Dependencies/integration: uses four skeletons (`exceptions`, `exceptions_ext`, `exceptions_fail`, `exceptions_assert`), a jump table map, packet fixtures, and attach-target rewriting for extension/tracing programs. Risks/study notes: this is a policy-rich harness encoding which combinations may target exception callbacks or subprogs; verifier log substring checks are important for understanding intended rejection modes.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/exe_ctx.c`
- Purpose: validates execution-context detection by pinning the process to CPU 0, attaching `test_ctx`, triggering a BPF program that should cause task, hardirq, and softirq contexts on that CPU, then polling BSS counters until all are nonzero.
- Dependencies/integration: uses `test_ctx.skel.h`, affinity syscalls, and `bpf_prog_test_run_opts()`. Risks/study notes: timing-sensitive polling and CPU-0 availability assumptions can make this flaky on constrained systems.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/exhandler.c`
- Purpose: checks exception-handler behavior during invalid pointer dereference in a tracepoint path by forking after attach and asserting `exception_triggered` became nonzero.
- Dependencies/integration: uses `exhandler_kern.skel.h` and `fork()/waitpid()` as trigger source. Risks/study notes: minimal user-space logic; semantic detail is explained in the comment and lives in the BPF program.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fd_array.c`
- Purpose: user-space-only tests for `bpf_prog_load_opts.fd_array`. It builds trivial XDP programs referencing one map, then checks how extra map/BTF FDs are retained, deduplicated, rejected, or bounded; helper routines inspect program map IDs and object existence after FD closure.
- Dependencies/integration: uses raw map/BTF creation APIs, `bpf_prog_get_info_by_fd()`, `bpf_map_get_fd_by_id()`, and `bpf_btf_get_fd_by_id()`. Risks/study notes: good reference for program-side ownership semantics of external FDs; some cleanup paths intentionally ignore invalid-close errors.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fd_htab_lookup.c`
- Purpose: concurrency stress test for outer hash-table lookup/update of inner-map FDs. It initializes an outer map, spawns writer and reader pthreads, repeatedly replaces inner arrays, and ensures readers either see consistent values or benign `-ENOENT` when an old map is gone.
- Dependencies/integration: uses `fd_htab_lookup.skel.h`, pthreads, and `bpf_map_get_fd_by_id()`. Risks/study notes: race-heavy by design; error encoding via `ERR_TO_RETVAL()` helps pinpoint failure stage.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fentry_fexit.c`
- Purpose: combined smoke test for lightweight `fentry` and `fexit` skeletons. It loads both, attaches both, test-runs one program, and then expects every `__u64` in each BSS block to be `1`.
- Dependencies/integration: uses `fentry_test.lskel.h`, `fexit_test.lskel.h`, and `bpf_prog_test_run_opts()`. Risks/study notes: relies on BSS layout being all result counters; the stray `printf()` is diagnostic noise rather than test logic.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fentry_test.c`
- Purpose: tests normal fentry attach/detach/re-attach behavior and a separate many-args scenario. `fentry_test_common()` attaches, verifies double-attach fails, test-runs, checks all BSS counters, detaches, zeros BSS, and repeats.
- Dependencies/integration: uses `fentry_test.lskel.h`, `fentry_many_args.skel.h`, and `trigger_module_test_read(1)` for the many-args case. Risks/study notes: good example of using generated lightweight-skeleton attach helpers like `__test1__attach()`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_bpf2bpf.c`
- Purpose: large harness for tracing and function-replacement against other BPF programs. `test_fexit_bpf2bpf_common()` loads a target BPF object, sets attach targets for all programs in another object, attaches them, optionally runs the target, and validates data-map counters and `bpf_link_info`; many wrappers cover simple tracing, freplace, multi-attach, incompatible loads, cgroup-program fentry, and progmap ownership.
- Dependencies/integration: uses multiple skeletons/objects (`bind4_prog`, `freplace_progmap`, `xdp_dummy`, many raw `.bpf.o` files), BTF lookups, `bpf_program__attach_trace()`, `bpf_program__attach_freplace()`, and `bpf_prog_test_run_opts()`. Risks/study notes: this is a central BPF-to-BPF ABI test; pay attention to attach-target IDs, verifier-failure substring checks, and the distinction between tracing target compatibility and map owner-type propagation.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_sleep.c`
- Purpose: regression test for safely detaching fentry/fexit programs while a traced syscall is in progress. It clones a child that does two `nanosleep()` calls, waits until entry count reaches two and exit count one, closes program FDs and detaches, kills the child, then verifies the bypassed `fexit` did not run again.
- Dependencies/integration: uses `fexit_sleep.lskel.h`, manual stack allocation with `mmap(MAP_STACK)`, `clone()`, and direct reads of BSS counters. Risks/study notes: explicitly timing- and trampoline-lifecycle-sensitive; comments document the intended kernel-side rewrite/freeing scenario.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_stress.c`
- Purpose: serial stress test for maximum fexit trampoline links. It queries `get_bpf_max_tramp_links()`, loads that many tiny tracing programs attached to `bpf_fentry_test1`, creates links for each, and ensures at least one test run succeeds.
- Dependencies/integration: uses `libbpf_find_vmlinux_btf_id()`, raw `bpf_prog_load()`, `bpf_link_create()`, and `bpf_prog_test_run_opts()`. Risks/study notes: resource-heavy and deliberately serial; main value is exercising link-limit handling.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_test.c`
- Purpose: mirrors `fentry_test.c` for fexit. `fexit_test_common()` verifies attach, duplicate attach rejection, test-run success, BSS counter updates, detach, and clean re-attach; `fexit_many_args()` covers argument marshalling on a module-triggered path.
- Dependencies/integration: uses `fexit_test.lskel.h`, `fexit_many_args.skel.h`, and `trigger_module_test_read(1)`. Risks/study notes: same structure as the fentry test, so it is useful for comparing entry/exit trampoline behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fib_lookup.c`
- Purpose: exercises `bpf_fib_lookup` across IPv4/IPv6 neighbor states, direct-table lookups, source-address derivation, and mark-based policy routing. It sets up a custom netns topology and routing state, writes lookup parameters into BSS, test-runs one program per case, and checks return code, selected addresses, MAC, and post-lookup `tbid` zeroing.
- Dependencies/integration: uses `fib_lookup.skel.h`, `network_helpers.h`, many `ip`/sysctl setup calls, and `struct bpf_fib_lookup` passed through BSS. Risks/study notes: environment construction is complex but readable; this file is a strong study artifact for exact helper-flag semantics like `BPF_FIB_LOOKUP_SKIP_NEIGH`, `SRC`, `MARK`, `DIRECT`, and `TBID`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/file_reader.c`
- Purpose: validates file-reading helpers against `/proc/self/exe`, including faulting and non-faulting paths, plus a negative suite. It preloads `file_contents` from the executable, finds the executable base address, pages out a 512K region with `MADV_PAGEOUT`, attaches one selected program, opens `/proc/self/exe` as trigger, and checks `err`/`run_success`.
- Dependencies/integration: uses `file_reader.skel.h`, `file_reader_fail.skel.h`, `dladdr()`, `madvise()`, and BSS fields `user_buf`, `pid`, `err`, `run_success`. Risks/study notes: depends on executable mapping behavior and pageout support; selective autoload by program name is the main harness mechanism.
