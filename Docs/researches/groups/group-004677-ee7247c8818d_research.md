## `sources/bpf-next/tools/testing/vma/tests/merge.c`
- Purpose: exhaustive userland test coverage for VMA merge/split/expand/shrink paths, especially `vma_merge_new_range()`, `merge_existing()`, `vma_expand()`, `vma_shrink()`, and `vma_merge_extend()`.
- Important symbols: helper wrappers `merge_new()`, `expand_existing()`, `vmg_set_range()`, `vmg_set_range_anon_vma()`, `try_merge_new_vma()`; top-level tests like `test_merge_new()`, `test_merge_existing()`, `test_vma_merge_with_close()`, `test_dup_anon_vma()`, `test_vmi_prealloc_fail()`.
- Dependencies: relies on the VMA test harness types/macros (`struct vma_merge_struct`, `VMA_ITERATOR`, `ASSERT_*`, `alloc_and_link_vma()`, `cleanup_mm()`, `dummy_anon_vma`, maple tree helpers). It assumes kernel-like VMA semantics are reproduced in userspace shims.
- Integration role: this is the behavioral contract for merge logic. It documents expected downgrade behavior when full merges are blocked by `vm_ops->close`, sticky flags, anon_vma incompatibility, or special flags.
- Risks: dense stateful setup means failures are easy to misdiagnose; many tests mutate iterator and merge state manually, so regressions in helper setup can cascade. Comments also note one historical ambiguity where a close-hook rejection was previously surfaced like OOM.
- Study notes: the most valuable cases are partial-merge fallback rules, sticky-flag propagation, anon_vma cloning/unlink-on-failure, and “delete-neighbor only if safe” semantics.

## `sources/bpf-next/tools/testing/vma/tests/mmap.c`
- Purpose: smoke test for `__mmap_region()` creating and merging adjacent mappings into expected VMAs.
- Important symbols: `test_mmap_region_basic()` maps four regions, then checks merged layout and `mm.map_count`.
- Dependencies: uses `current->mm`, VMA iteration, and the same VMA test harness cleanup helpers as other tests.
- Integration role: validates that mmap entrypoints reuse underlying merge logic correctly, not just low-level merge helpers.
- Risks: coverage is intentionally narrow; it only exercises mergeable anonymous-like ranges with matching flags/pgoff continuity.
- Study notes: the assertions on resulting `vm_start`, `vm_end`, and `vm_pgoff` show how offset continuity is expected to drive merge eligibility.

## `sources/bpf-next/tools/testing/vma/tests/vma.c`
- Purpose: tests low-level VMA flag bitmap APIs plus `copy_vma()` behavior.
- Important symbols: `compare_legacy_flags()` bridges old `vm_flags_t` and new `vma_flags_t`; tests cover set/clear/test/any/all/diff/and/count helpers, word-level helpers for wide flag sets, and `test_copy_vma()`.
- Dependencies: relies on macros like `mk_vma_flags()`, `ASSERT_FLAGS_*`, `legacy_to_vma_flags()`, `vma_flags_to_legacy()`, and structures `vm_area_struct` / `vm_area_desc`.
- Integration role: acts as regression protection for the flag-type migration and compatibility layer with legacy kernel flag encoding.
- Risks: conditional logic under `NUM_VMA_FLAG_BITS > 64` means some paths only compile/test in wider configurations; portability depends on bitmap layout assumptions.
- Study notes: `test_vma_flags_unchanged()` is the key compatibility test, while `test_copy_vma()` shows that copying may trigger merge into an adjacent VMA rather than always creating a distinct object.

## `sources/bpf-next/tools/testing/vma/vma_internal.h`
- Purpose: userspace shim that masks the real kernel `mm/vma_internal.h` and defines enough types/macros to compile VMA tests outside the kernel.
- Important symbols/config: reuses kernel include guard `__MM_VMA_INTERNAL_H`; forces `CONFIG_MMU` and `CONFIG_PER_VMA_LOCK`; defines bitmap-backed `mm_flags_t` and `vma_flags_t`, `vm_flags_t`, `pgoff_t`, `pgprot_t`, and warning/assertion macros.
- Dependencies: pulls in many kernel headers plus local shims `include/stubs.h`, `include/dup.h`, and `include/custom.h`.
- Integration role: this is the ABI bridge for the test environment; it controls what kernel internals are emulated and how.
- Risks: shadowing the kernel header means divergence from upstream type/layout changes can silently invalidate tests. The file explicitly depends on external code defining `NUM_MM_FLAG_BITS` and `NUM_VMA_FLAG_BITS`.
- Study notes: the typedefs here are foundational for interpreting all VMA test files.

## `sources/bpf-next/tools/testing/vsock/Makefile`
- Purpose: builds the vsock test binaries `vsock_test`, `vsock_diag_test`, `vsock_perf`, and `vsock_uring_test`.
- Important symbols/config: shared `CFLAGS` include local, `tools/include`, and `usr/include`; `vsock_test` links `-lpthread`, `vsock_uring_test` links `-luring`; dependency files generated via `-MMD`.
- Dependencies: depends on common objects `timeout.o`, `control.o`, `util.o`, and optional zerocopy helpers.
- Integration role: defines how the vsock test suite is assembled and installed under `VSOCK_INSTALL_PATH`.
- Risks: hardcoded include paths assume kernel tools tree layout; installation is gated on `VSOCK_INSTALL_PATH`.
- Study notes: build graph makes `util.c`, `control.c`, and `timeout.c` the shared substrate for all vsock executables.

## `sources/bpf-next/tools/testing/vsock/control.c`
- Purpose: TCP-based synchronization channel used to coordinate client/server phases of vsock tests.
- Important symbols: global `control_fd`; `control_init()`, `control_cleanup()`, `control_writeln()`, `control_readln()`, `control_expectln()`, `control_writeulong()`, `control_readulong()`, `control_cmpln()`.
- Dependencies: sockets API, `getaddrinfo()`, timeout helpers, and `setsockopt_int_check()` from `util.c`.
- Integration role: prevents race conditions between peer test processes, especially around listen/connect timing and barrier synchronization.
- Risks: entire module exits on most errors instead of propagating failures; global singleton `control_fd` makes it process-global and non-reentrant.
- Study notes: `control_readln()` grows the buffer in 80-byte increments and reads one byte at a time, prioritizing simplicity over efficiency.

## `sources/bpf-next/tools/testing/vsock/control.h`
- Purpose: public interface for the control-channel helpers.
- Important symbols: declarations for init/cleanup, line IO, ulong IO, and line comparison.
- Dependencies: only `stdbool.h`.
- Integration role: shared by all multi-process vsock test binaries.
- Risks: API is intentionally process-global because implementation hides a single static fd.
- Study notes: the header shows that control traffic is line-oriented text, with ulong wrappers layered on top.

## `sources/bpf-next/tools/testing/vsock/msg_zerocopy_common.c`
- Purpose: validates zerocopy completion notifications from the socket error queue.
- Important symbols: `vsock_recv_completion()` inspects `struct cmsghdr` and `struct sock_extended_err`, checks `SOL_VSOCK`, `VSOCK_RECVERR`, `SO_EE_ORIGIN_ZEROCOPY`, and whether fallback-to-copy occurred.
- Dependencies: `recvmsg(MSG_ERRQUEUE)`, Linux errqueue ABI, constants from `msg_zerocopy_common.h`.
- Integration role: shared assertion helper for zerocopy feature tests and perf tooling.
- Risks: expects exact ABI shape and semantics from kernel errqueue delivery; any transport-specific deviation aborts the program.
- Study notes: the optional `zerocopied` pointer lets callers distinguish “must be zerocopy”, “must be copied fallback”, and “don’t care”.

## `sources/bpf-next/tools/testing/vsock/msg_zerocopy_common.h`
- Purpose: exposes zerocopy errqueue helpers and defines missing vsock errqueue constants when libc headers do not.
- Important symbols/config: fallback `SOL_VSOCK=287`, `VSOCK_RECVERR=1`, declaration of `vsock_recv_completion()`.
- Dependencies: `stdbool.h`.
- Integration role: portability shim for userland vsock zerocopy tests.
- Risks: constant fallbacks assume current kernel ABI values.
- Study notes: this file is ABI-relevant because the numeric socket option and cmsg constants must match the running kernel.

## `sources/bpf-next/tools/testing/vsock/timeout.c`
- Purpose: minimal timeout framework for blocking syscalls in single-threaded tests.
- Important symbols: global `volatile bool timeout`; `sigalrm()`, `timeout_begin()`, `timeout_check()`, `timeout_end()`, `timeout_usleep()`.
- Dependencies: `alarm(2)`, `nanosleep(2)`, SIGALRM handler installed elsewhere.
- Integration role: shared guardrail so test processes fail fast instead of hanging indefinitely.
- Risks: not nestable; comments explicitly forbid mixing with other `alarm`/`sleep`-style APIs. Global flag/state also makes it unsuitable for multithreaded reuse.
- Study notes: callers are expected to wrap EINTR retry loops and call `timeout_check()` inside them.

## `sources/bpf-next/tools/testing/vsock/timeout.h`
- Purpose: timeout API declaration and default timeout constant.
- Important symbols/config: `TIMEOUT = 10` seconds and function prototypes.
- Integration role: common contract for all vsock support/test files.
- Study notes: the constant is embedded widely, so changing it affects synchronization and performance expectations across the suite.

## `sources/bpf-next/tools/testing/vsock/util.c`
- Purpose: shared utility layer for vsock tests: signal setup, address parsing, connect/accept wrappers, send/recv assertions, ioctl polling, test runner orchestration, hashing, iovec allocation, socket-option verifiers, and transport detection.
- Important symbols: `init_signals()`, `vsock_*` bind/connect/listen/accept helpers, `send_buf()/recv_buf()`, `run_tests()`, `skip_test()/pick_test()`, `alloc_test_iovec()/free_test_iovec()`, `setsockopt_*_check()`, `get_transports()`.
- Dependencies: timeout/control modules, epoll/ioctl/mmap/sysfs-like `/proc/kallsyms`, Linux vsock ABI, `struct test_case` from `util.h`.
- Integration role: this is the core harness layer underpinning every vsock functional test binary.
- Risks: many helpers terminate the process on failure, which simplifies tests but couples utility code tightly to standalone executables. `alloc_test_iovec()` uses pointer arithmetic on `void *`, relying on GNU C extensions.
- Study notes: `run_tests()` implements a strict peer barrier protocol over the control socket; `get_transports()` infers loaded transports by scanning kallsyms for known registration symbols.

## `sources/bpf-next/tools/testing/vsock/util.h`
- Purpose: shared declarations, enums, and transport metadata for vsock tools.
- Important symbols/config: transport enum generated via `KNOWN_TRANSPORTS(x)`, `transport_ksyms[]`, `TRANSPORTS_G2H/H2G/LOCAL`, `enum test_mode`, `struct test_opts`, `struct test_case`, utility prototypes.
- Dependencies: Linux bitops/kernel helpers and `linux/vm_sockets.h`.
- Integration role: central public API for the vsock tools subtree.
- Risks: enum generation depends on `__COUNTER__`, which is compiler-specific but supported in GCC/Clang.
- Study notes: `transport_ksyms[]` is key to understanding how transport autodetection in `util.c` maps to loaded kernel implementations.

## `sources/bpf-next/tools/testing/vsock/vsock_diag_test.c`
- Purpose: test suite for `vsock_diag` netlink diagnostics, validating reported socket presence and states.
- Important symbols: `struct vsock_stat`, netlink helpers `send_req()`, `recv_resp()`, `read_vsock_stat()`, lookup/check helpers, and three tests: no sockets, listen socket, connected socket.
- Dependencies: `NETLINK_SOCK_DIAG`, `struct vsock_diag_req/msg`, Linux list macros, common vsock harness utilities.
- Integration role: verifies kernel diagnostic observability, not data-plane behavior.
- Risks: assumes exact mapping from vsock state to TCP state constants (`TCP_CLOSE`, `TCP_LISTEN`, etc.), which is ABI-sensitive.
- Study notes: inode matching via `fstat(fd)` to `vdiag_ino` is the core mechanism linking userspace fds to diagnostic entries.

## `sources/bpf-next/tools/testing/vsock/vsock_perf.c`
- Purpose: standalone throughput benchmark for AF_VSOCK stream sockets, with optional MSG_ZEROCOPY.
- Important symbols/config: tunables `buf_size_bytes`, `vsock_buf_bytes`, `port`, `zerocopy`; helpers `memparse()`, `vsock_increase_buf_size()`, `run_receiver()`, `run_sender()`.
- Dependencies: raw socket APIs, polling, `msg_zerocopy_common`, socket buffer size options `SO_VM_SOCKETS_BUFFER_*`.
- Integration role: performance/benchmark tool, separate from pass/fail regression tests.
- Risks: `current_nsec()` returns `time_t`, which may be narrower than nanosecond timestamps on some ABIs; sender waits for one completion per send and therefore measures a specific synchronous zerocopy pattern, not peak pipelined throughput.
- Study notes: receiver reports both wall-clock throughput and cumulative time spent inside `read()`.

## `sources/bpf-next/tools/testing/vsock/vsock_test.c`
- Purpose: main AF_VSOCK functional regression suite covering stream/seqpacket semantics, socket options, queue accounting, transport bugs, linger/shutdown, MSG_PEEK, invalid buffers, zerocopy subtests, and specific historical bug reproducers.
- Important symbols: large `test_cases[]` table and many focused client/server test functions such as `test_stream_multiconn_*`, `test_seqpacket_msg_bounds_*`, `test_stream_transport_uaf_client`, `test_stream_transport_change_*`, `test_stream_tx_credit_bounds_*`.
- Dependencies: shared harness modules plus zerocopy helpers from `vsock_test_zerocopy.h`; many Linux-specific ABIs (`SIOCOUTQ`, `SIOCINQ`, `SO_LINGER`, `SO_RCVLOWAT`, transport-specific behavior).
- Integration role: primary executable for validating vsock kernel behavior end-to-end across host/guest peers.
- Risks: several tests intentionally depend on implementation details or race windows, documented in comments; these may become flaky or stale as kernel internals evolve.
- Study notes: the suite mixes correctness tests, ABI tests, and bug-trigger tests. The transport-release/transport-change cases are especially useful for security/stability archaeology because they encode prior UAF/null-deref scenarios.

## `sources/bpf-next/tools/testing/vsock/vsock_test_zerocopy.c`
- Purpose: focused MSG_ZEROCOPY feature tests for vsock, including fallback cases, invalid iovecs, empty errqueue handling, and a corruption regression test.
- Important symbols: `struct vsock_test_data`, `test_data_array[]`, `test_client()/test_server()`, stream/seqpacket wrappers, `test_stream_msgzcopy_empty_errq_*`, `test_stream_msgzcopy_mangle_*`.
- Dependencies: utility layer for iovec allocation/hash comparison, control channel for peer verification, errqueue completion helper.
- Integration role: modular sub-suite plugged into `vsock_test`.
- Risks: test expectations depend on peer buffer sizing and zerocopy fallback semantics; some cases are stream-only because seqpacket returns `EMSGSIZE`.
- Study notes: the table-driven design documents which payload layouts should stay zerocopied versus fall back to copy, making it a compact spec for userspace-visible zerocopy behavior.

## `sources/bpf-next/tools/testing/vsock/vsock_test_zerocopy.h`
- Purpose: public declarations for zerocopy test entrypoints used by `vsock_test`.
- Important symbols: client/server function prototypes for normal zerocopy, empty errqueue, and corruption tests.
- Dependencies: `util.h`.
- Integration role: keeps the big main test driver split across files.
- Study notes: only exposes test entrypoints, not helper internals.

## `sources/bpf-next/tools/testing/vsock/vsock_uring_test.c`
- Purpose: io_uring-based vsock transmission tests, with and without zerocopy sendmsg.
- Important symbols: `struct vsock_io_uring_test`, `test_data_array[]`, `vsock_io_uring_client()`, `vsock_io_uring_server()`, and four wrappers for normal vs zerocopy send.
- Dependencies: `liburing`, shared vsock harness, `enable_so_zerocopy_check()`, iovec allocation/hash helpers.
- Integration role: validates that io_uring data-path integration works with AF_VSOCK and with MSG_ZEROCOPY.
- Risks: the server loop uses `iov.iov_len = data_len` rather than remaining length, relying on kernel short-read semantics rather than bounding reads tightly.
- Study notes: unlike the plain zerocopy tests, this file does not inspect the error queue; success is inferred from completion and end-to-end payload hash.

## `sources/bpf-next/tools/thermal/lib/Makefile`
- Purpose: builds and installs the `libthermal_tools` shared/static library and pkg-config metadata.
- Important symbols/config: version triplet `0.0.2`, architecture-sensitive `lib` vs `lib64`, includes from `tools/scripts` and `tools/build`, outputs `libthermal_tools.so.$(VERSION)` and `.a`.
- Dependencies: kernel tools build system, libnl headers, `tools/lib/thermal/include`.
- Integration role: foundational build recipe for thermal userland utilities in this subtree.
- Risks: `override CFGLAS += ...` looks like a typo for `CFLAGS`/`LDFLAGS`, so those lines may be ineffective. Install targets also depend on external templates and docs not shown here.
- Study notes: the library is intended for reuse by `thermal-engine` and `thermometer`.

## `sources/bpf-next/tools/thermal/lib/log.c`
- Purpose: small logging backend with syslog/stdout/stderr routing and string-to-level parsing.
- Important symbols: globals `__ident`, `__options`; `log_str2level()`, `logit()`, `log_init()`, `log_exit()`.
- Dependencies: libc stdio/syslog.
- Integration role: shared logging service for thermal tools.
- Risks: `logit()` reuses the same `va_list` for `vsyslog()` and multiple `vfprintf()` calls without `va_copy`, which is undefined behavior after the first consumer. `log_init()` also rejects levels numerically greater than `LOG_DEBUG`, which matches syslog priority ordering but is easy to misread.
- Study notes: output selection is bitmask-driven (`TO_SYSLOG`, `TO_STDOUT`, `TO_STDERR`).

## `sources/bpf-next/tools/thermal/lib/log.h`
- Purpose: logging API and convenience macros.
- Important symbols/config: output flags, `logit()` prototype, macros `DEBUG/INFO/WARN/...`, plus `__maybe_unused` fallback.
- Integration role: lightweight common façade over `log.c`.
- Risks: `DEBUG` prefixes function and line, while the other macros do not; callers need to include newlines in format strings themselves.
- Study notes: all thermal tools use this header instead of direct `syslog()` in newer code.

## `sources/bpf-next/tools/thermal/lib/mainloop.c`
- Purpose: simple epoll-based event loop abstraction.
- Important symbols: global `epfd`, `exit_mainloop`; `struct mainloop_data`; `mainloop()`, `mainloop_add()`, `mainloop_del()`, `mainloop_init()`, `mainloop_exit()`, `mainloop_fini()`.
- Dependencies: epoll and callback function pointers from `mainloop.h`.
- Integration role: dispatch engine for `thermal-engine` and `thermometer`.
- Risks: `mainloop_add()` allocates `mainloop_data`, but `mainloop_del()` and `mainloop_fini()` never free it, so registrations leak. `mainloop_fini()` closes `epfd` but does not reset it to `-1`.
- Study notes: callback return `> 0` is treated as “stop the loop successfully”.

## `sources/bpf-next/tools/thermal/lib/mainloop.h`
- Purpose: declares the epoll-based mainloop API.
- Important symbols: `mainloop_callback_t` and the lifecycle/add/del functions.
- Integration role: thin shared interface layer.
- Study notes: callbacks receive the fd and opaque user data only; event masks are not exposed.

## `sources/bpf-next/tools/thermal/lib/thermal-tools.h`
- Purpose: umbrella header re-exporting common thermal utility modules.
- Important symbols: includes `log.h`, `mainloop.h`, `uptimeofday.h`.
- Integration role: convenience include for tools like `thermal-engine`.
- Risks: guard macro is `__THERMAL_TOOLS`, a short generic name with some collision risk.
- Study notes: this file contains no logic, just API aggregation.

## `sources/bpf-next/tools/thermal/lib/uptimeofday.c`
- Purpose: compute a stable “time since boot” wall-clock in milliseconds and provide millisecond-to-timespec conversion.
- Important symbols: globals `__offset`, `__tv`; `uptimeofday_init()`, `getuptimeofday_ms()`, `msec_to_timespec()`.
- Dependencies: `sysinfo()`, `gettimeofday()`.
- Integration role: timestamp source for thermometer output and timer configuration helpers.
- Risks: uses `gettimeofday()` and a boot-time offset, so wall-clock adjustments after initialization can skew readings.
- Study notes: timestamps are intended to be monotonic-ish boot-relative values, not absolute UTC time.

## `sources/bpf-next/tools/thermal/lib/uptimeofday.h`
- Purpose: declarations for uptime/timespec helpers.
- Important symbols: `uptimeofday_init()`, `getuptimeofday_ms()`, `msec_to_timespec()`.
- Dependencies: sysinfo/time headers.
- Integration role: common utility API for thermal tools.
- Study notes: `msec_to_timespec()` is reused by timerfd setup paths.

## `sources/bpf-next/tools/thermal/thermal-engine/Makefile`
- Purpose: builds the `thermal-engine` executable against `libthermal_tools`, `libthermal`, `libconfig`, and libnl.
- Important symbols/config: include paths for thermal lib and thermal UAPI headers; link flags to both local thermal libraries.
- Dependencies: successful prior build of `tools/thermal/lib` and `tools/lib/thermal`.
- Integration role: standalone app build recipe.
- Risks: manual single-rule build omits dependency generation and assumes library search paths are valid at runtime/link time.
- Study notes: version is embedded via `-D VERSION=\"0.0.1\"`, though the C file shown does not use it.

## `sources/bpf-next/tools/thermal/thermal-engine/thermal-engine.c`
- Purpose: event-driven thermal monitoring daemon using the thermal netlink library.
- Important symbols: `struct options`, `struct thermal_data`, many callback functions for thermal zone/trip/cdev/governor/threshold events, `ops` callback table, `thermal_event()`, `options_init()`, `main()`.
- Dependencies: external `thermal.h` library API (`thermal_init`, `thermal_zone_discover`, `thermal_events_handle`, `thermal_cmd_*`, iterators), plus shared logging/mainloop utilities.
- Integration role: demonstrates and operationalizes the thermal userspace library by subscribing to events, discovering zones, installing thresholds, and logging state changes.
- Risks: several callbacks assume lookup success, e.g. `thermal_zone_find_by_id()` results are dereferenced without null checks. `gov_change()` uses `strcpy()` into `tz->governor` with no visible bounds enforcement.
- Study notes: the startup flow is discover zones, flush/add thresholds, print current state, then attach the thermal event fd to the epoll mainloop.

## `sources/bpf-next/tools/thermal/thermometer/Makefile`
- Purpose: builds the `thermometer` utility against `libthermal_tools` and `libconfig`.
- Important symbols/config: local include of `tools/thermal/lib`, runtime link against `-lthermal_tools -lconfig`, target name `thermometer`.
- Integration role: build recipe for the polling-based capture tool.
- Risks: like `thermal-engine`, it is a simple single-file link rule without dependency generation.
- Study notes: version macro `0.0.1` is compiled in and used by the program.

## `sources/bpf-next/tools/thermal/thermometer/thermometer.c`
- Purpose: configurable thermal-zone temperature recorder that polls `/sys/class/thermal`, writes timestamped traces, and can optionally launch/stop a child workload.
- Important symbols: `struct options`, `struct tz_regex`, `struct configuration`, `struct tz`, `struct thermometer`; config helpers `configuration_init()`, discovery/setup `thermometer_init()` / `thermometer_start()`, runtime control `thermometer_execute()`, `thermometer_wait()`, `thermometer_stop()`.
- Dependencies: `libconfig`, regex, timerfd/signalfd, shared `mainloop` and `uptimeofday` utilities, Linux thermal sysfs.
- Integration role: a data-capture frontend built on the reusable thermal utility library rather than the netlink thermal library.
- Risks: multiple unchecked allocations/IO paths. `sprintf`, `strcpy`, and `asprintf` are used on path/name data. `mainloop` registrations and allocated regex/name arrays are never freed. Long option entry for `--syslog` incorrectly uses `required_argument` even though the handler expects a flag.
- Study notes: configuration is regex-based per thermal-zone type; each matched zone gets its own `timerfd` and output file with `timestamp(ms) temp` rows.

## `sources/bpf-next/tools/thermal/thermometer/thermometer.conf`
- Purpose: example/default libconfig snippet selecting thermal zones to monitor.
- Important symbols/config: one `thermal-zones` entry matching `cpu[0-9]-thermal` with `polling = 100`.
- Integration role: drives `configuration_init()` matching logic in `thermometer.c`.
- Risks: only one regex is defined; unmatched zones are ignored unless no config is provided and wildcard fallback is used.
- Study notes: polling values are milliseconds, matching `thermometer_start()` timer setup.

## `sources/bpf-next/tools/thermal/tmon/Makefile`
- Purpose: builds the ncurses-based `tmon` thermal monitor.
- Important symbols/config: pulls `Build.include` for `cc-option`, sets `VERSION=1.0`, links math/pthread and ncurses/panel via pkg-config fallback logic, object list `tmon.o tui.o sysfs.o pid.o`.
- Dependencies: ncurses/panel development packages and additional source files not shown (`tmon.c`, `tui.c`, `tmon.h`).
- Integration role: older interactive thermal tool build recipe.
- Risks: dynamic pkg-config probing can vary across environments; some objects referenced are outside this prompt, so only partial behavior is visible here.
- Study notes: includes a `valgrind` convenience target and simple install/uninstall targets.

## `sources/bpf-next/tools/thermal/tmon/pid.c`
- Purpose: PID controller implementation used by `tmon` for experimental cooling-device control.
- Important symbols: global `struct pid_params p_param`; cached inputs `xk_1`, `xk_2`; `init_thermal_controller()`, `controller_reset()`, `controller_handler()`.
- Dependencies: globals from `tmon.h` such as `ticktime`, `target_temp_user`, `LIMIT_HIGH/LOW`, and `set_ctrl_state()`.
- Integration role: control loop layer that converts temperature error into cooling-device state adjustments.
- Risks: apparent bug in sample history update: `xk_2 = xk_1` occurs after `xk_1 = xk`, so both become the current sample instead of shifting the previous sample. That weakens the derivative term. Gains are also hardcoded, not tuned.
- Study notes: the controller stops and resets when temperature is at least 3 degrees below target, reflecting a guard-band policy rather than continuous control.

## `sources/bpf-next/tools/thermal/tmon/sysfs.c`
- Purpose: sysfs discovery and polling layer for `tmon`, covering thermal zones, trip points, cooling-device bindings, temperature history, and control-device writes.
- Important symbols: global `ptdata`, `trip_type_name[]`, `trec[]`, `cur_thermal_record`; helpers `sysfs_set_ulong()`, `sysfs_get_ulong()`, `sysfs_get_string()`, `probe_cdev()`, `get_trip_point_data()`, `find_tzone_tp()`, `find_tzone_cdev()`, `scan_tzones()`, `scan_cdevs()`, `probe_thermal_sysfs()`, `update_thermal_data()`, `set_ctrl_state()`, `get_ctrl_state()`.
- Dependencies: sysfs thermal ABI, many globals/types/macros from `tmon.h`, libc directory scanning, syslog.
- Integration role: hardware/topology model and runtime sensor/control I/O backend for `tmon`.
- Risks: string parsing is brittle (`strtok()` mutates input, `get_instance_id()` assumes token structure); many helpers ignore return values from sysfs reads/writes. `sysfs_set_ulong()` and `sysfs_get_ulong()` compute `ret` but always return `0` on success paths regardless of actual conversion count.
- Study notes: `probe_thermal_sysfs()` first counts max instances to size arrays, then rescans to populate zone/cdev metadata. `update_thermal_data()` also logs samples and cooling-device state, making it the main periodic data collection path.
