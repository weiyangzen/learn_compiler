## `sources/bpf-next/tools/testing/selftests/bpf/test_maps.c`
- Purpose: monolithic selftest binary for eBPF map behavior, covering CRUD semantics, iteration, per-CPU maps, queue/stack semantics, sockmap/map-in-map cases, reuseport arrays, access flags, large maps, and parallel stress.
- Important symbols/config:
  - Global `skips` and `map_opts`; `map_opts.map_flags` is toggled between `0` and `BPF_F_NO_PREALLOC` in `main()`, so the whole suite is rerun under both allocation modes.
  - `run_parallel()`/`__run_parallel()` fork child processes for concurrency tests.
  - Retry helpers `can_retry()`, `map_update_retriable()`, `map_delete_retriable()` back off on transient map update/delete failures in contested hash-map tests.
  - `run_all_tests()` is the core suite; extra map-specific tests are appended from `<map_tests/tests.h>`.
- Dependencies:
  - libbpf APIs: `bpf_map_create`, `bpf_map_update_elem`, `bpf_prog_attach`, `bpf_object__find_map_by_name`, `bpf_prog_test_load`, etc.
  - Local helpers/macros from `bpf_util.h`, `test_maps.h`, `testing_helpers.h`.
  - External BPF objects: `sockmap_parse_prog.bpf.o`, `sockmap_verdict_prog.bpf.o`, `sockmap_tcp_msg_prog.bpf.o`, `test_map_in_map*.bpf.o`.
- Integration role: validates kernel/userspace ABI for map syscalls and libbpf wrappers; exercises map types used elsewhere in selftests and verifies expected errno contracts.
- Risks:
  - Heavy reliance on `assert()` and `exit(1)` means the binary is fail-fast and not resilient to partial test continuation.
  - Many tests require kernel feature support, privileges, loopback networking, cgroups, or specific map/program types; skips are selective, not universal.
  - Global `map_opts` mutation and randomized delays can make failures mode-specific and timing-sensitive.
  - `test_sockmap()` and reuseport tests depend on live sockets and forked children; cleanup paths are complex.
- Study notes:
  - `test_hashmap*`, `test_arraymap*`, `test_queuemap`, `test_stackmap` encode the expected syscall semantics per map type.
  - `test_map_parallel()` is the best place to study concurrent update/delete expectations under `BPF_F_NO_PREALLOC`.
  - `test_map_in_map()` explicitly checks inner-map cleanup after load failure by scanning map IDs, which is useful for object lifetime analysis.

## `sources/bpf-next/tools/testing/selftests/bpf/test_maps.h`
- Purpose: tiny shared header for map selftests.
- Important symbols/config:
  - `CHECK(...)` prints `__func__`, `__LINE__`, a tag, then `exit(-1)` on failure.
  - Declares global `skips`.
  - Defines `retry_for_error_fn` and exports `map_update_retriable(...)`.
- Dependencies: standard C headers only; consumed by `test_maps.c`.
- Integration role: provides a lightweight failure/reporting contract distinct from the richer `test_progs.h` harness macros.
- Risks:
  - `CHECK` terminates the process immediately, so callers cannot accumulate failures.
  - Macro returns no value on success, so it is only suitable for statement-expression style use.
- Study notes: this header is intentionally minimal because `test_maps.c` mostly uses raw `assert()` and libbpf syscalls directly.

## `sources/bpf-next/tools/testing/selftests/bpf/test_progs.c`
- Purpose: main generic selftests runner for BPF program-oriented tests, with filtering, subtests, logging capture, JSON reporting, worker processes, watchdog timeouts, network namespace setup, and cgroup setup.
- Important symbols/config:
  - Global `env` (`struct test_env`) is the central runtime state.
  - `stdio_hijack*()` captures stdout/stderr into per-test or per-subtest memstreams unless running verbose in the main process.
  - Watchdog pipeline: `watchdog_init()`, `watchdog_start()`, `watchdog_timer_func()`, `watchdog_stop()`.
  - Test selection/filtering: `glob_match`, `should_run`, `should_run_subtest`, `parse_arg`.
  - Parallel mode: `server_main()` manages worker processes over `SOCK_SEQPACKET`; `dispatch_thread()` sends `MSG_DO_TEST` and reconstructs logs/subtests.
  - Test registry is generated from `<prog_tests/tests.h>` into `prog_test_defs[]`.
- Dependencies:
  - Local framework headers: `test_progs.h`, `testing_helpers.h`, `cgroup_helpers.h`, `network_helpers.h`, `json_writer.h`.
  - libbpf/BTF APIs and kernel keyring syscall (`add_key`) via `register_session_key()`.
  - External test module `bpf_testmod.ko` via helper functions.
- Integration role: this is the harness that turns many independent test sources into a selectable, parallelizable test suite with consistent logging and pass/fail accounting.
- Risks:
  - Global mutable state plus worker IPC makes correctness sensitive to ordering and cleanup.
  - The stdout redirection model is glibc-specific; non-glibc builds fall back to weaker behavior.
  - Failures in namespace/cgroup reset paths call `exit(EXIT_ERR_SETUP_INFRA)`, so harness infrastructure issues abort the whole run.
  - Worker/server message protocol is hand-rolled and size-fixed; mismatches would fail hard.
- Study notes:
  - `run_one_test()` is the core execution lifecycle for a single test.
  - `dump_test_log()` and JSON emission show how results are materialized for both humans and tooling.
  - `main()` is worth reading end-to-end because it wires argument parsing, feature setup, worker launch, and final summary.

## `sources/bpf-next/tools/testing/selftests/bpf/test_progs.h`
- Purpose: shared test harness API/macros for `test_progs`-style selftests.
- Important symbols/config:
  - Declares `enum verbosity`, filter structs, per-subtest/test state structs, IPC `struct msg`, and global `env`.
  - Assertion/reporting macros (`ASSERT_*`, `CHECK`, `PRINT_FAIL`) all route failures through `test__fail()` and stdout logging.
  - Helper inline utilities: `ptr_to_u64`, `u64_to_ptr`, `id_from_prog_fd`, `id_from_link_fd`.
  - Defines loader helpers like `RUN_TESTS(skel)` and `struct test_loader`.
- Dependencies:
  - Pulls in a large base of libc, kernel UAPI, libbpf, and local headers (`bpf_util.h`, `trace_helpers.h`, `testing_helpers.h`, etc.).
  - Includes generated/curated test lists from `<prog_tests/tests.h>`.
- Integration role: canonical interface between individual test files and the generic harness in `test_progs.c`.
- Risks:
  - Macros depend on local identifiers like `duration`/`tattr.duration`; misuse outside intended patterns can miscompile.
  - Some helpers assume libbpf-style error pointers or valid fd semantics.
- Study notes:
  - The distinction between `ASSERT_*` and `CHECK*` matters: both report, but assertions are designed for common test expectations with consistent wording.
  - `struct test_env` fields explain nearly all global runtime behavior seen in `test_progs.c`.

## `sources/bpf-next/tools/testing/selftests/bpf/test_select_reuseport_common.h`
- Purpose: small shared ABI header for reuseport-related tests/programs.
- Important symbols/config:
  - `enum result` enumerates pass/drop outcome buckets.
  - `struct cmd` carries `reuseport_index` and `pass_on_failure`.
  - `struct data_check` packs packet metadata fields and trailing payload metadata (`len`, `hash`); `equal_check_end[0]` is a zero-length marker used as a layout boundary.
- Dependencies: only `<linux/types.h>`.
- Integration role: shared layout contract between userspace tests and BPF programs for reuseport selection validation.
- Risks:
  - Binary layout is implicit ABI; field order and widths must stay stable.
  - Zero-length array usage is compiler-specific GNU C style.
- Study notes: the header is purely structural; behavior must be inferred from consumers, not from this file alone.

## `sources/bpf-next/tools/testing/selftests/bpf/test_sockmap.c`
- Purpose: standalone sockmap/sockhash userspace test driver that loads BPF objects, configures cgroup sockops/sockmap programs, sets up TCP sockets, and runs many `sendmsg`/`sendpage`/TLS/data-integrity scenarios.
- Important symbols/config:
  - Global sockets (`s1/s2/c1/c2/p1/p2`), map/prog/link arrays, and many global knobs (`txmsg_*`, `ktls`, `peek_flag`, `skb_use_parser`).
  - `sockmap_options` carries runtime options like verbosity, whitelist/blacklist, data verification, rate, and message geometry.
  - `populate_progs()` opens either `test_sockmap_kern.bpf.o` or `test_sockhash_kern.bpf.o`, records program/map handles by iteration order and fixed map names.
  - `run_options()` attaches parser/verdict/txmsg programs, populates control maps, executes the requested mode, then detaches and zeroes maps.
  - `msg_loop()` and `msg_verify_data()` are the core data path exercisers/validators.
- Dependencies:
  - libbpf map/program/link APIs.
  - `cgroup_helpers.h` for cgroup setup/cleanup.
  - External BPF objects named by `BPF_SOCKMAP_FILENAME` and `BPF_SOCKHASH_FILENAME`.
- Integration role: focused protocol/data-plane validator for sockmap/sockhash behavior outside the generic `test_progs` harness.
- Risks:
  - Extensive global mutable flags make test composition stateful; `test_reset()` is crucial.
  - `populate_progs()` assumes stable program iteration order and map names in the BPF object.
  - Uses `system()` for some command execution patterns indirectly via cgroup helpers and process control; also depends on CAP_NET_ADMIN-like privileges and kernel TLS support.
  - Data verification logic around push/pop/cork overlaps is subtle and easy to break.
- Study notes:
  - Read `test_txmsg_*` families to see how each BPF data-manipulation mode is encoded through side maps.
  - `msg_verify_date_prep()` and `msg_verify_data()` capture the expected transformed byte stream model.

## `sources/bpf-next/tools/testing/selftests/bpf/test_tag.c`
- Purpose: verifies that kernel-reported BPF program tags match a userspace SHA-256-derived tag over the raw instruction stream.
- Important symbols/config:
  - Global `prog[BPF_MAXINSNS]`.
  - Generators: `bpf_gen_imm_prog()` and `bpf_gen_map_prog()`.
  - `tag_from_fdinfo()` reads `/proc/<pid>/fdinfo/<fd>` and parses `prog_tag`.
  - `tag_from_alg()` computes the digest via `AF_ALG` `sha256`.
  - `do_test()` loads many program lengths and compares the first 8 bytes of the hash/tag.
- Dependencies:
  - libbpf loading helper `bpf_test_load_program()` from `testing_helpers.h`.
  - Kernel `AF_ALG` hashing socket API.
- Integration role: checks consistency of kernel BPF tag generation against the instruction image userspace sees/constructs.
- Risks:
  - Test assumes `prog_tag` format and hash truncation semantics are stable.
  - `srand(time(NULL))` in `bpf_gen_imm_prog()` makes instruction sequences nondeterministic across runs, though only equality between two tag sources matters.
  - Uses `assert()` heavily; any environment mismatch aborts immediately.
- Study notes:
  - The map-program path resets map-FD-containing instructions after load, implying the digest comparison is over the finalized pre-load instruction sequence, not a map-fd-patched residual buffer.

## `sources/bpf-next/tools/testing/selftests/bpf/test_tcp_hdr_options.h`
- Purpose: shared definitions for TCP header option selftests, including option bitfields and, conditionally, BPF-program-side helpers/maps.
- Important symbols/config:
  - `struct bpf_test_option`, `struct hdr_stg`, `struct linum_err`.
  - Option flag bit positions and masks (`OPTION_F_*`, `OPTION_MASK`).
  - TCP option constants and header size limits.
  - Under `BPF_PROG_TEST_TCP_HDR_OPTIONS`: `lport_linum_map`, helper inlines for sockops callback flags, `RET_CG_ERR()` macro that records `__LINE__` and error in a map keyed by `local_port`.
- Dependencies:
  - Base file only needs this header’s types; the conditional section assumes BPF C environment and helper availability.
- Integration role: dual-use header bridging userspace-visible structs and BPF-program-side error/reporting helpers.
- Risks:
  - `__attribute__((packed))` makes layout precise but can create alignment-sensitive accesses.
  - Conditional compilation means the header serves two different compilation contexts; changes must preserve both.
- Study notes:
  - `RET_CG_ERR()` is the key debugging aid: it records exact failing source line into a map for later userspace inspection.

## `sources/bpf-next/tools/testing/selftests/bpf/test_tcpbpf.h`
- Purpose: shared state layout for TCP BPF tests.
- Important symbols/config:
  - `struct tcpbpf_globals` packs counters and tunables like retransmits, segment counters, bytes, close events, saved SYN flags, and window clamps.
- Dependencies: none besides C preprocessing.
- Integration role: ABI contract for a global map/shared state between userspace tests and BPF-side logic.
- Risks:
  - Pure layout ABI; field order and widths must remain synchronized with BPF object expectations.
- Study notes: no behavior lives here; use it as a map value schema reference.

## `sources/bpf-next/tools/testing/selftests/bpf/test_tcpnotify.h`
- Purpose: shared layout/constants for TCP notify tests.
- Important symbols/config:
  - `struct tcpnotify_globals` with `total_retrans` and `ncalls`.
  - `struct tcp_notifier` event payload with four byte-sized fields.
  - `TESTPORT` fixed at `12877`.
- Dependencies: none beyond include guards.
- Integration role: userspace/BPF ABI for perf-event payload validation and global counters.
- Risks:
  - Fixed port constant can collide in hostile environments.
  - Include guard name `_TEST_TCPBPF_H` is misleading/reused naming, though still functional locally.
- Study notes: event validation in userspace depends on exact byte values in `struct tcp_notifier`.

## `sources/bpf-next/tools/testing/selftests/bpf/test_tcpnotify_user.c`
- Purpose: userspace driver for a TCP retransmit notification test using a cgroup sockops BPF program and perf-buffer callbacks.
- Important symbols/config:
  - `dummyfn()` validates the `tcp_notifier` payload bytes `de ad be ef` and increments `rx_callbacks`.
  - `tcp_notifier_poller()` loops on `perf_buffer__poll()`.
  - `verify_result()` compares map-reported `ncalls` with received callback count.
  - `main()` loads `test_tcpnotify_kern.bpf.o`, attaches to a cgroup, creates a perf buffer, injects packet loss with `iptables`, runs `nc`, reads `global_map`, waits, and compares counts.
- Dependencies:
  - libbpf object/map/perf-buffer APIs.
  - `cgroup_helpers.h`.
  - External tools invoked through `system()`: `iptables`, `nc`.
- Integration role: end-to-end user/kernel validation that the BPF sockops program both updates counters and emits perf events during retransmit conditions.
- Risks:
  - Depends on external commands and firewall state; failures may be environmental rather than code regressions.
  - Uses a sleep-based wait (`sleep(10)`) instead of event-based completion.
  - Error cleanup is partial: object/program handles are not explicitly closed here.
- Study notes:
  - This file is a good example of the older libbpf object API plus perf-buffer polling with a dedicated pthread.

## `sources/bpf-next/tools/testing/selftests/bpf/test_verifier.c`
- Purpose: large standalone verifier regression harness that loads synthetic BPF programs, applies map/prog/BTF fixups, checks verifier accept/reject results and logs, optionally runs loaded programs, and validates rewritten instructions.
- Important symbols/config:
  - `struct bpf_test` is the central testcase schema: instructions, fixup indices, expected/unexpected rewritten subsequences, expected verifier strings, runtime test data, BTF info, and flags.
  - Program generators/fillers: `bpf_fill_*` helpers populate large or special instruction streams.
  - Fixup infrastructure: `do_test_fixup()` creates required maps/program arrays/BTF-backed maps and patches instruction immediates/BTF IDs.
  - Log/program validation: `cmp_str_seq()`, `find_all_insn_subseqs()`, `check_xlated_program()`.
  - Privilege handling: `set_admin()`, `is_admin()`, `test_as_unpriv()`, `get_unpriv_disabled()`.
- Dependencies:
  - libbpf program/map/BTF APIs.
  - Local helpers from `autoconf_helper.h`, `unpriv_helpers.h`, `cap_helpers.h`, `bpf_rand.h`, `test_btf.h`, `testing_helpers.h`.
  - Huge testcase table from `<verifier/tests.h>`.
- Integration role: primary verifier conformance/regression binary, covering instruction validation, rewrite behavior, helper/map capability constraints, kfuncs, BTF-backed maps, and privileged/unprivileged load paths.
- Risks:
  - Very stateful and environment-sensitive: kernel config, capabilities, JIT, unprivileged sysctl, `bpf_testmod`, and supported map/prog types all affect results.
  - Uses a massive fixed log buffer and string matching heuristics; expected log strings are fragile across verifier message changes.
  - Dynamic fixup paths can skip tests silently when features are unavailable.
- Study notes:
  - `struct bpf_test` is the key to understanding the suite design.
  - `do_test_single()` is the full testcase lifecycle: fixup, load, log check, translated-insn check, test-run execution.
  - The file tests both semantic result and transformed machine-independent program form, not just accept/reject.

## `sources/bpf-next/tools/testing/selftests/bpf/test_xdp_features.sh`
- Purpose: shell harness for the `xdp_features` binary, running it across several XDP actions inside a veth/netns topology.
- Important symbols/config:
  - Creates a unique namespace `ns1-XXXXXX`, a veth pair `v1`/`v0`, assigns IPv4/IPv6 addresses, enables GRO, disables TX checksum offload.
  - `test_xdp_features()` runs sequential cases for `XDP_PASS`, `XDP_DROP`, `XDP_ABORTED`, `XDP_TX`, `XDP_REDIRECT`, and `XDP_NDO_XMIT`.
  - Uses `wait_for_dut_server()` polling `ss -tlp | grep -q xdp_features`.
- Dependencies:
  - External commands: `ip`, `ethtool`, `ss`, `pidof`, `kill`.
  - Binary `./xdp_features`.
- Integration role: black-box orchestration around an XDP test binary, ensuring appropriate network topology and cleanup.
- Risks:
  - Minimal error reporting because setup output is redirected to `/dev/null`.
  - Process detection via `pidof xdp_features` can kill unrelated instances.
  - Relies on polling for readiness rather than a stronger handshake.
- Study notes: this script is orchestration-only; feature semantics live in `xdp_features`, which is not shown here.

## `sources/bpf-next/tools/testing/selftests/bpf/test_xsk.sh`
- Purpose: shell runner for AF_XDP selftests, primarily over temporary veth pairs, with optional physical-interface mode.
- Important symbols/config:
  - Sources `xsk_prereqs.sh`, so most helper functions (`validate_root_exec`, `exec_xskxceiver`, `cleanup_exit`, etc.) are external.
  - Generates random interface suffixes from `/dev/urandom`, sets MTU 1500, can enable busy-poll sysfs tuning.
  - Supports `-v`, `-d`, `-i`, `-m`, `-l`, `-t`, `-h`.
  - Runs two phases: normal softirq mode, then busy-poll mode.
- Dependencies:
  - External sourced script `xsk_prereqs.sh`.
  - Tools: `ip`, `/proc/sys`, `/sys/class/net`, and the `${XSKOBJ}` executable.
- Integration role: environment setup and repeated execution wrapper for AF_XDP tests.
- Risks:
  - Heavy dependence on external sourced definitions means this file alone is incomplete operationally.
  - Writes to global sysctls/sysfs knobs and disables IPv6 on created interfaces.
  - Debug/list/help paths short-circuit before cleanup in some flows by design.
- Study notes:
  - The script’s main value is topology/setup automation; actual per-test logic is delegated to `xskxceiver` and the sourced prereq helpers.

## `sources/bpf-next/tools/testing/selftests/bpf/testing_helpers.c`
- Purpose: shared utility implementation for parsing test selectors, loading BPF objects/programs with test flags, managing kernel modules, reading translated programs, and querying environment capabilities.
- Important symbols/config:
  - Selector parsers: `parse_num_list`, `parse_test_list`, `parse_test_list_file`.
  - Program loading helpers: `bpf_prog_test_load`, `bpf_test_load_program`, `testing_prog_flags`.
  - Module helpers: `load_module*`, `unload_module`, `load_bpf_testmod`, `unload_bpf_testmod`, `kern_sync_rcu`.
  - `get_xlated_program()` pulls post-verifier instructions out of `bpf_prog_info`.
  - `is_jit_enabled()` reads `/proc/sys/net/core/bpf_jit_enable`.
- Dependencies:
  - libbpf APIs plus local `disasm.h`, `test_progs.h`, `testing_helpers.h`.
  - Module syscalls `finit_module`, `delete_module`, `membarrier`.
- Integration role: shared substrate used by both generic harnesses and standalone tests to normalize program loading flags and environment interactions.
- Risks:
  - `parse_num_list()` uses `realloc(set, new_len)` instead of `new_len * sizeof(bool)`, which is correct only because `bool` is one byte on supported platforms; it is still a brittle assumption.
  - Module loading/unloading requires privileged environment and can affect global kernel state.
  - `bpf_prog_test_load()` assumes the first program in an object is the intended test program.
- Study notes:
  - `testing_prog_flags()` feature-probes optional program flags once and caches them.
  - `get_xlated_program()` is the key helper consumed by verifier tests checking rewrite output.

## `sources/bpf-next/tools/testing/selftests/bpf/testing_helpers.h`
- Purpose: declaration header for shared selftest helper functions and a few tiny utilities.
- Important symbols/config:
  - Declares parser helpers, BPF program load helpers, module helpers, `get_xlated_program()`, `testing_prog_flags()`, `is_jit_enabled()`.
  - `get_time_ns()` inline wraps `clock_gettime(CLOCK_MONOTONIC)`.
  - Defines `TO_STR` stringification helpers.
- Dependencies: libbpf headers and `<time.h>`.
- Integration role: common interface layer consumed across many selftests in this subset.
- Risks:
  - Exposes low-level helpers that assume privileged operations and libbpf-compatible environments.
- Study notes: pair with `testing_helpers.c`; this header is the stable utility surface for the visible selftest code.
