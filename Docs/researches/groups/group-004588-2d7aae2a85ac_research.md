## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_csum_diff.c`
- Purpose: table-driven selftest for a BPF checksum-diff program, covering push-only, pull-only, diff, and edge cases.
- Key symbols: `struct testcase` carries source/destination buffers, byte lengths, checksum seed, and expected `result`; `push_tests`, `pull_tests`, `diff_tests`, `edge_tests` encode fixtures, including endian-specific expectations for odd byte counts.
- Execution path: `test_csum_diff()` opens a fresh `csum_diff_test` skeleton per case, sets `rodata->{to,from}_buff_len` before load, copies payloads into `bss`, sets `seed`, then `trigger_csum_diff()` invokes `compute_checksum` via `bpf_prog_test_run_opts()` and reads `skel->bss->result`.
- Dependencies/integration: depends on libbpf skeleton APIs, `test_progs.h` assertions, and BPF-side `compute_checksum`/`result` globals.
- Risks/study notes: odd-length cases are byte-order sensitive; error in `trigger_csum_diff()` returns `-1` through an `unsigned short`, so failures would surface as `0xffff` rather than a distinct signed error.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_dst_clear.c`
- Purpose: verifies a TCX-attached BPF program sees an skb destination entry and clears it for a loopback UDP send.
- Key symbols: `IPV4_IFACE_ADDR`, `UDP_TEST_PORT`; BPF-visible results are `skel->bss->had_dst` and `dst_cleared`.
- Execution path: loads `test_dst_clear`, adds `1.0.0.1/8` to `lo`, attaches `dst_clear` to loopback with `bpf_program__attach_tcx()`, sends a UDP datagram to that address, then asserts the BPF program observed and cleared the dst.
- Dependencies/integration: uses `network_helpers.h` for `make_sockaddr()`, system `ip` tooling through `SYS()`, and loopback interface index via `if_nametoindex("lo")`.
- Risks/study notes: test mutates loopback addressing and assumes `ip`/TCX support; cleanup only destroys the skeleton, so address teardown is left to harness/environment.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_global_funcs.c`
- Purpose: aggregates many global-function BPF selftests and adds a focused check for BTF ctx-argument rewriting metadata.
- Key symbols: `RUN_TESTS(test_global_func1..17, deep_stack, ctx_args)`; `subtest_ctx_arg_rewrite()` inspects `bpf_prog_info.func_info` and object BTF; `check_ctx_arg_type()` validates rewritten parameters become `PTR -> STRUCT bpf_perf_event_data`.
- Execution path: skips the rewrite subtest if kernel BTF exposes native `bpf_subprog_arg_info` support, otherwise loads `arg_tag_ctx_perf`, fetches func info via `bpf_prog_get_info_by_fd()`, loads object BTF by `info.btf_id`, and checks subprogram prototypes by name.
- Dependencies/integration: depends on internal libbpf/BTF helpers (`libbpf_internal.h`, `btf_helpers.h`) and on skeletons generated for each companion BPF object.
- Risks/study notes: this is metadata-focused, not behavioral; it is sensitive to evolving kernel BTF formats and explicit name matching of subprograms.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_ima.c`
- Purpose: end-to-end IMA helper test covering inode hash, file hash, fresh vs stale digests, kernel_read_file hooks, and deny behavior.
- Key symbols: `_run_measured_process()` drives `./ima_setup.sh`; ring buffer callback `process_sample()` stores up to `MAX_SAMPLES` hashes; `test_init()` resets BPF feature toggles in `ima__bss`.
- Execution path: loads/attaches `ima`, creates a temp measured directory, runs six staged scenarios, polls `ring_buffer__consume()`, and compares sample counts/hash relationships, including the kernel-version-dependent stale-digest branch in Test #3.
- Dependencies/integration: relies on `ima.skel.h`, a ringbuf map, external `ima_setup.sh`, child process exec/fork, and BPF globals like `monitored_pid`, `use_ima_file_hash`, `enable_bprm_creds_for_exec`, `enable_kernel_read_file`, `test_deny`.
- Risks/study notes: test behavior intentionally varies with kernel commit state for IMA freshness semantics; sample ordering is assumed; cleanup is shell-script based.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_ldsx_insn.c`
- Purpose: validates signed-extension behavior for load instructions across map values, probed memory, and BPF context fields.
- Key symbols: `test_map_val_and_probed_memory()`, `test_ctx_member_sign_ext()`, `test_ctx_member_narrow_sign_ext()`; BPF status comes from `bss` fields like `done1`, `ret1`, `int_member`, `set_optlen`, `set_mark`.
- Execution path: selectively autoloads only needed programs, skips if `rodata->skip` is set, then uses module-triggered reads, cgroup getsockopt attach, or `bpf_prog_test_run_opts()` with `__sk_buff` context to exercise sign extension.
- Dependencies/integration: uses `trigger_module_test_read()`, cgroup helpers, `pkt_v4` packet fixture, and skeleton programs `_getsockopt`/`_tc`.
- Risks/study notes: heavily environment-dependent on kernel support flagged by `skip`; assertions check both control flow (`done*`) and sign-extended values (`-1`, `-2`).

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_local_storage.c`
- Purpose: exercises task-, inode-, and socket-local storage maps via both direct map syscalls and LSM-triggered behavior.
- Key symbols: `check_syscall_operations()` covers lookup/create/read/delete lifecycle on a local storage map; `run_self_unlink()` execs a copied `rm` binary that tries to unlink itself; `TEST_STORAGE_VALUE` is the expected stored payload.
- Execution path: loads/attaches `local_storage`, opens a pidfd for current task, validates task storage syscalls, copies `/bin/rm` into a temp dir for inode-storage checks, runs self-unlink expecting `EPERM`, moves the binary to trigger rename-path handling, then starts an IPv6 server to exercise socket storage.
- Dependencies/integration: depends on `local_storage.skel.h`, `network_helpers.h`, `task_local_storage_helpers.h`, LSM hooks on the BPF side, and kernel support for `pidfd_open`.
- Risks/study notes: uses shell `cp`, `mv`, `rm -rf`; mixes positive storage-map syscall tests with policy enforcement checks via `skel->data->{task,inode,sk}_storage_result`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_lsm.c`
- Purpose: validates basic LSM BPF attachment, re-attach rejection, hook execution counts, helper copy behavior, and tail-call map update semantics.
- Key symbols: `stack_mprotect()` tries to mark stack executable; `exec_cmd()` runs `true`; `test_lsm()` checks `bprm_count`, `mprotect_count`, `copy_test`; `test_lsm_tailcall()` updates `jmp_table`.
- Execution path: `test_lsm_basic()` loads `lsm`, runs `test_lsm()` twice to confirm detach/re-attach works while double-attach of an already linked program fails; tailcall subtest loads `lsm_tailcall` and tests program-map updates, expecting first update path to fail and second to succeed per `CHECK_FAIL` usage.
- Dependencies/integration: relies on LSM-enabled kernel, companion skeletons, raw syscalls like `setdomainname`, and libbpf generic `bpf_program__attach()`.
- Risks/study notes: tailcall subtest is subtle because success/failure expectations are encoded through `CHECK_FAIL`; `exec_cmd()` returns raw child status, so `ASSERT_OK(err)` assumes normal zero exit.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_mmap_inner_array.c`
- Purpose: checks that an inner array map can be mmapped and updated indirectly through an outer map association observed by BPF.
- Key symbols: `inner_array_fd`, `outer_map`, `bss->{pid,pid_match,outer_map_match,done}`, and `data->match_value`.
- Execution path: opens/loads the skeleton, mmaps one page of `inner_array`, attaches programs, sets current PID in BSS, waits briefly, confirms no outer-map match and `*val == 0`, then inserts `inner_array_fd` into `outer_map` keyed by PID and expects BPF to mark done and write `match_value` into the mmapped page.
- Dependencies/integration: depends on mmap-able BPF array-map support and libbpf `bpf_map__update_elem()`.
- Risks/study notes: synchronization is via `usleep(1)`, so timing assumptions are minimal but still implicit; validates both control-plane wiring and data-plane shared mapping.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_overhead.c`
- Purpose: microbenchmark comparing task rename overhead with no BPF and with different attachment types.
- Key symbols: `MAX_CNT`, `time_get_ns()`, `test_task_rename()`, hard-coded BPF program names `prog1..prog5`, and kernel function `__set_task_comm`.
- Execution path: opens raw object `./test_overhead.bpf.o`, locates kprobe/kretprobe/raw tracepoint/fentry/fexit programs by name, loads them once, pins execution to CPU 0, runs a baseline rename loop, then attaches one program type at a time and prints events/sec.
- Dependencies/integration: uses low-level libbpf object APIs instead of skeletons, `/proc/self/comm` writes as workload, and `prctl(PR_GET_NAME/PR_SET_NAME)` to restore task name.
- Risks/study notes: benchmark prints results rather than asserting thresholds; results are workload- and system-dependent, so this is diagnostic/perf-regression oriented.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_profiler.c`
- Purpose: smoke-tests three profiler program variants by loading, attaching, and invoking a raw-tracepoint program via test-run context.
- Key symbols: `sanity_run()` passes a synthetic `__u64 args[] = {1,2,3}` context and expects nonzero `retval`; skeletons are `profiler1`, `profiler2`, `profiler3`.
- Execution path: each skeleton is opened/loaded, attached, and its `raw_tracepoint__sched_process_exec` program is run with `bpf_prog_test_run_opts()`.
- Dependencies/integration: includes shared BPF-side declarations from `progs/profiler.h` and depends on raw tracepoint program test-run support.
- Risks/study notes: very narrow validation; it confirms load/attach/test-run viability, not profiling correctness across live events.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_skb_pkt_end.c`
- Purpose: validates an skb-oriented BPF program that depends on proper packet-end handling under checksum-complete test-run mode.
- Key symbols: `sanity_run()` feeds `pkt_v4` with `BPF_F_TEST_SKB_CHECKSUM_COMPLETE` and expects `retval == 123`; main program is `main_prog`.
- Execution path: opens/loads/attaches `skb_pkt_end`, then invokes `main_prog` via `bpf_prog_test_run_opts()`.
- Dependencies/integration: uses `network_helpers.h` packet fixture and libbpf skeleton attach/test-run APIs.
- Risks/study notes: minimalist harness; all substantive semantics are in the unseen BPF program, while user space only verifies the expected return code.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_strncmp.c`
- Purpose: tests BPF `strncmp` helper semantics and verifier rejection of invalid call patterns.
- Key symbols: `trigger_strncmp()` reads `skel->bss->cmp_ret`; `strncmp_full_str_cmp()` perturbs each byte relative to `rodata->target`; negative subtests autoload specific bad programs and expect load failure.
- Execution path: `test_strncmp_ret()` loads and attaches `do_strncmp`, sets `target_pid`, then covers empty string, identical string, non-null-terminated buffer, and byte-wise less-than/greater-than cases. Other subtests validate load rejection for non-const size, writable target, and non-null-terminated target.
- Dependencies/integration: depends on `strncmp_test.skel.h` with BPF globals `str`, `cmp_ret`, and constant target string in rodata.
- Risks/study notes: synchronization is again via tiny `usleep(1)`; test carefully separates runtime semantics from verifier-policy checks.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_assoc.c`
- Purpose: validates program-to-struct_ops association rules, reuse across maps, and lifetime behavior when callbacks are invoked directly and from timers.
- Key symbols: `bpf_program__assoc_struct_ops()`, struct_ops maps `st_ops_map_{a,b}`, syscall/tracing programs, and timer observability via `timer_cb_run`, `timer_test_1_ret`, `timer_ns`.
- Execution path: first subtest asserts valid and invalid manual associations before attach, then triggers both tracing- and test-run-based callback execution. Reuse subtest checks parallel associations across two maps. Timer subtests verify callback invocation while references exist and after userspace drops the struct_ops map reference.
- Dependencies/integration: relies on three separate skeletons and kernel kfuncs invoked by BPF-side syscall programs.
- Risks/study notes: `st_ops_assoc_in_timer_no_uref` intentionally closes program/map FDs after attach to test deferred timer behavior; busy-waits on `READ_ONCE(...timer_cb_run)`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_id_ops_mapping.c`
- Purpose: checks struct_ops ID to ops mapping across two independently loaded struct_ops instances.
- Key symbols: `bpf_map_get_info_by_fd()` populates `bpf_map_info.id`; each skeleton stores the other's or its own map ID into `bss->st_ops_id`; `syscall_prog` and tracing path both exercise `.test_1`.
- Execution path: loads two skeletons, captures each `st_ops_map` ID, writes IDs into corresponding BSS, attaches both, triggers trace path via `sys_gettid()`, then runs each syscall program via `bpf_prog_test_run_opts()` and expects `test_err == 0`.
- Dependencies/integration: depends on paired skeletons whose BPF side understands `st_ops_id` and mapping logic.
- Risks/study notes: this is an inter-object identity test; success depends on kernel map IDs being surfaced consistently through BPF-side lookup logic.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_kptr_return.c`
- Purpose: umbrella entry point for struct_ops kptr-return verifier/runtime tests.
- Key symbols: `RUN_TESTS(struct_ops_kptr_return)` plus four fail cases: wrong type, invalid scalar, nonzero offset, and local kptr.
- Dependencies/integration: all logic is delegated to separate skeleton-based test objects; this file only registers them with the harness.
- Risks/study notes: useful as an index of covered failure modes, but it contains no local assertions or setup beyond `RUN_TESTS()` dispatch.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_maybe_null.c`
- Purpose: verifies verifier treatment of nullable struct_ops pointers with and without explicit null checks.
- Key symbols: `maybe_null()` expects `struct_ops_maybe_null__open_and_load()` to succeed; `maybe_null_fail()` expects `struct_ops_maybe_null_fail__open_and_load()` to return an error pointer.
- Execution path: runs the success and failure cases as separate subtests because verifier outcomes happen at load time and are simpler to isolate in separate BPF objects.
- Dependencies/integration: depends on two skeletons split specifically to separate valid and invalid verifier states.
- Risks/study notes: local code is intentionally thin; the important design note is the compile-unit split to avoid mixed verifier expectations in one object.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_module.c`
- Purpose: broad libbpf struct_ops/module integration test covering load-time struct_ops wiring, zeroed-field validation, callback nulling, forgotten callbacks, incompatible signatures, detach semantics, and unsupported ops.
- Key symbols: `check_map_info()` inspects `btf_vmlinux_id` and expects BTF object name `bpf_testmod`; `attach_ops_and_check()` attaches a struct_ops map and verifies `test_1_result`/`test_2_result`; several skeletons cover specialized cases.
- Execution path: `test_struct_ops_load()` customizes `testmod_1` fields before load, disables unused autoload/autocreate, checks map info, and attaches two maps expecting different `test_2_result`s. Other subtests validate rejected non-zeroed extension fields, allowed signature mismatch, nulling out supported callbacks, diagnostic logging for forgotten callbacks, and EPOLLHUP after `bpf_link__detach()`.
- Dependencies/integration: uses kernel module `bpf_testmod` BTF identity, libbpf log capture, epoll on link FDs, and multiple companion skeletons.
- Risks/study notes: this file mixes positive and negative libbpf contract tests; it is especially useful for studying how struct_ops map contents drive auto-loading and error reporting.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_multi_args.c`
- Purpose: harness entry point for a multi-argument struct_ops test object.
- Key symbols: single `RUN_TESTS(struct_ops_multi_args)`.
- Dependencies/integration: delegates all meaningful logic to the generated skeleton test.
- Risks/study notes: no local setup or assertions; treat it as a registration stub.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_multi_pages.c`
- Purpose: verifies that attaching a struct_ops map whose generated trampolines span more than one page succeeds.
- Key symbols: `do_struct_ops_multi_pages()`, `multi_pages` struct_ops map, and transient `bpf_link *link`.
- Execution path: open/load skeleton, attach struct_ops map, immediately destroy link and skeleton.
- Dependencies/integration: relies on BPF-side program volume/shape causing >1 page of trampoline code, noted in the comment.
- Risks/study notes: this is a pure load/attach smoke test; architecture sensitivity is acknowledged in the comment (“at least for x86”).

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_no_cfi.c`
- Purpose: checks module registration behavior for struct_ops types with and without CFI stubs.
- Key symbols: `load_bpf_test_no_cfi()` opens `bpf_test_no_cfi.ko`, calls `finit_module()`, then `delete_module("bpf_test_no_cfi", 0)`.
- Execution path: kernel module self-validates expected registration successes/failures; userspace only asserts load/unload succeeded overall.
- Dependencies/integration: depends on the `.ko` file being built and on module-loading privileges/support.
- Risks/study notes: most logic lives in the module, not here; failure diagnosis from this file alone will be shallow.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_refcounted.c`
- Purpose: dispatches struct_ops refcounting tests and three negative verifier cases.
- Key symbols: `RUN_TESTS(struct_ops_refcounted)` and fail cases for ref leak, global subprog use, and tail call.
- Dependencies/integration: purely harness glue to companion skeleton objects.
- Risks/study notes: like other `RUN_TESTS` wrappers, this file is a coverage index rather than an implementation site.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_sysctl.c`
- Purpose: large table-driven cgroup-sysctl test suite covering manual instruction programs, helper semantics, parser helpers (`strtoul`/`strtol`), load/attach rejection, and object-file based policies.
- Key symbols: `struct sysctl_test` with inline `insns`, attach type, sysctl path, access mode, expected result state; helper routines `probe_prog_length()`, `fixup_sysctl_value()`, `load_sysctl_prog_*()`, `access_sysctl()`, `run_test_case()`.
- Execution path: each case either loads inline bytecode with verifier logs or loads `test_sysctl_prog.bpf.o`, optionally patches immediate values from the live sysctl file, attaches to a cgroup, performs read/write access on `/proc/sys/...`, and classifies result as `LOAD_REJECT`, `ATTACH_REJECT`, `OP_EPERM`, or `SUCCESS`.
- Dependencies/integration: depends on `cgroup_helpers.h`, direct BPF instruction macros, cgroup attach API, and live kernel sysctl behavior.
- Risks/study notes: this file is a rich ABI/helper reference because it encodes exact helper call conventions and expected errno behavior; some cases depend on current sysctl contents or kernel support for specific helpers.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_task_local_data.c`
- Purpose: validates the userspace task-local-data library and BPF visibility of task-local storage under normal use, key-creation races, and constrained dynamic-size configurations.
- Key symbols: `TLD_DEFINE_KEY(value0_key, ...)`, `reset_tld()`, global `tld_keys`, thread worker functions, and BPF-visible `bss->test_value*`.
- Execution path: basic test creates static/dynamic keys, enforces size/count limits, and uses 32 threads to write/read thread-specific values while serializing BPF program runs with `global_mutex`. Race test repeatedly spawns threads racing `tld_create_key()`, then checks no data overlap and successful BPF reads. Dynamic-size test creates as many int slots as allowed, verifies overflow yields `-E2BIG`, and confirms BPF can still read the static key.
- Dependencies/integration: includes `task_local_data.h` directly with compile-time configuration macros, plus a skeleton whose `task_main` program reads TLD values from `tld_data_map`.
- Risks/study notes: this file exercises both library metadata management and BPF integration; direct manipulation of `tld_meta_p` is explicitly test-only and not normal API usage.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_task_work.c`
- Purpose: tests BPF task-work support by attaching perf-event programs that enqueue task work and write user-pointer-derived data into different map types.
- Key symbols: `perf_event_open()`, `struct elem { char data[128]; struct bpf_task_work tw; }`, `verify_map()`, and `task_work_run(prog_name, map_name)`.
- Execution path: forks a busy child, loads only one selected program from `task_work`, sets `bss->user_ptr` to `"hello world"`, attaches that program to a perf event on the child, lets the child run/samples accumulate, waits for exit, then scans the chosen map and expects every populated element to contain the expected string. Final subtest dispatches `task_work_fail`.
- Dependencies/integration: relies on perf events, BPF task-work ABI, map iteration via `bpf_map__lookup_elem()`, and two skeleton families (`task_work`, `task_work_fail`).
- Risks/study notes: skips gracefully when CPU cycle perf events are unsupported; `verify_map()` treats “no processed values” as failure, so the test needs actual sampled task work to have fired.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tc_edt.c`
- Purpose: end-to-end traffic-shaping test verifying a TC BPF EDT program enforces an approximate target throughput over a veth pair in separate namespaces.
- Key symbols: namespace names, fixed IPv4 addresses, `TARGET_RATE_MBPS`, `TX_BYTES_COUNT`, `RATE_ERROR_PERCENT`, `setup()`, `run_test()`.
- Execution path: creates client/server namespaces and veths, configures `fq` qdisc on server side, attaches `tc_prog` to `veth2`, writes `target_rate` into BSS, transfers 1 MB over TCP, times the transfer with `get_time_ns()`, and asserts measured rate is within 2% of target.
- Dependencies/integration: uses `network_helpers.h` for namespace, server, connection, and send/recv orchestration; depends on `tc`/`ip` tooling and BPF TC program support.
- Risks/study notes: performance thresholds can be noisy in loaded environments; cleanup is manual namespace removal and happens only after `run_test()`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tc_tunnel.c`
- Purpose: comprehensive end-to-end TC encapsulation/decapsulation test matrix across many tunnel families, with kernel decap and BPF decap comparisons.
- Key symbols: `struct subtest_cfg` describes tunnel type, address family, extra decap args, FOU/MPLS requirements, GSO expectations, and program FDs; `subtests_cfg[]` enumerates all tunnel variants.
- Execution path: global `setup()` creates client/server namespaces and veth pair; `subtest_setup()` assigns addresses and finds per-tunnel encapsulation programs named `__encap_<tun>_<macmode>`; `run_test()` validates plain connectivity, then connectivity with client BPF encapsulation plus optional kernel decap, then BPF decap on server TC ingress.
- Dependencies/integration: depends on `test_tc_tunnel.skel.h`, many `ip`/`tc`/`sysctl` commands, FOU port management, MPLS kernel config, and `network_helpers` socket helpers.
- Risks/study notes: this file is highly environment-sensitive and encodes many protocol-specific branches; it is useful as a map of how the test harness composes tunnel coverage from a single configuration table.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_tunnel.c`
- Purpose: older broad tunnel selftest suite exercising metadata-mode tunnel devices with BPF programs across VXLAN, IPIP, XFRM, GRE, ERSPAN, GENEVE, and IP6TNL variants.
- Key symbols: many helpers to create/delete specific tunnel devices, static address constants for underlay/overlay, and `RUN_TEST(name, ...)` macro that isolates each subtest with setup/cleanup.
- Execution path: a dedicated thread runs all subtests to avoid namespace-side effects. Each subtest configures veth/tunnel devices, loads `test_tunnel_kern`, attaches set/get tunnel metadata programs to tunnel or veth TC hooks, optionally updates maps like `local_ip_map`, then validates via IPv4/IPv6 pings and some BSS reads (`xfrm_*` fields).
- Dependencies/integration: relies heavily on `ip`, `ip xfrm`, `ping`, `network_helpers.h`, and a single multi-program skeleton with protocol-specific programs.
- Risks/study notes: comments document packet flow well; the suite is operationally complex and mixes control-plane setup with dataplane validation, so failures can come from environment, protocol support, or BPF logic.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_veristat.c`
- Purpose: validates `veristat` CLI support for setting global variables in BPF objects and for reporting errors on bad paths.
- Key symbols: `struct fixture` tracks temp files and chosen `veristat` binary path; `__CHECK_STR` asserts substrings in captured output; tests cover direct `-G` assignments, `@file` input, range errors, unsupported pointer arrays, bad indexes, and missing indexes.
- Execution path: `init_fixture()` locates `./veristat` or `../veristat`, creates temp files, then each subtest shells out via `SYS`/`SYS_FAIL`, reads stdout/stderr from the temp file, and looks for exact textual evidence.
- Dependencies/integration: external binary `veristat`, built object `set_global_vars.bpf.o`, temp-file I/O, and shell execution through harness macros.
- Risks/study notes: assertions are string-based, so output wording is part of the tested interface; `init_fixture()` prints failure if binary is missing but still returns a fixture.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xdp_veth.c`
- Purpose: namespace/veth-based XDP integration tests for redirect chains, broadcast redirect via devmap groups, and devmap-egress program rewriting of source MACs.
- Key symbols: `struct net_configuration`/`veth_configuration` define a 3-veth topology; `attach_programs_to_veth_pair()` attaches local and remote programs; three scenario drivers are `xdp_veth_redirect()`, `xdp_veth_broadcast_redirect()`, and `xdp_veth_egress()`.
- Execution path: `create_network()` makes unique namespaces and veths, then each scenario loads the required skeleton objects, populates maps (`tx_port`, `map_all`, `redirect_flags`, `mac_map`, `map_egress`), attaches XDP programs in root and peer namespaces, generates traffic with `ping`, and inspects result maps/counters.
- Dependencies/integration: uses three skeleton families (`xdp_dummy`, `xdp_redirect_map`, `xdp_redirect_multi_kern`, `xdp_tx`), XDP attach APIs with varying modes, devmap/devmap-prog behavior, and `network_helpers.h` namespace helpers.
- Risks/study notes: coverage spans both attach-mode variants (`DRV_MODE`, `SKB_MODE`) and redirect flags (`BPF_F_BROADCAST`, `BPF_F_EXCLUDE_INGRESS`); cleanup is namespace-based, which keeps interface teardown simple but makes tests dependent on namespace operations succeeding.
