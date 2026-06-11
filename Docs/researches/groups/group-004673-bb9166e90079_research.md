## `sources/bpf-next/tools/testing/selftests/timers/rtcpie.c`
Purpose: kselftest for RTC periodic interrupt delivery and timing bounds, using `/dev/rtc0` by default and allowing an alternate device path. Important symbols: `default_rtc`, `RTC_IRQP_READ/SET`, `RTC_PIE_ON/OFF`, and the 10% tolerance check based on `timersub()` around blocking `read()`. Dependencies/integration: Linux RTC ioctls plus `kselftest.h`; it exercises the RTC class driver path after PIE moved to hrtimers. Risks/study notes: root-only higher rates are avoided here, unsupported RTCs are skipped or exit early, and failure handling restores `old_pie_rate` only through the `done:` path.

## `sources/bpf-next/tools/testing/selftests/timers/set-2038.c`
Purpose: meta-test that sets system time to boundary values around 1901, 2038, 2262, and max signed 64-bit, then runs companion tests to detect regressions. Important symbols: `KTIME_MAX`, `YEAR_2038`, `YEAR_2262`, `is32bits()`, `settime()`, and `do_tests()` invoking `./inconsistency-check`, `./nanosleep`, and `./nsleep-lat`. Dependencies/integration: requires privilege to call `settimeofday()` and assumes the helper binaries exist in the current directory. Risks/study notes: it mutates global system time, has a `-d` escape hatch for risky 32-bit rollover tests, and relies on external processes rather than in-process assertions.

## `sources/bpf-next/tools/testing/selftests/timers/set-tai.c`
Purpose: verifies that the TAI offset exposed via `adjtimex()` can be written and read back across offsets 1..60. Important symbols: `set_tai()` sets `tx.modes = ADJ_TAI` and writes `tx.constant`; `get_tai()` reads `tx.tai`. Dependencies/integration: depends on kernel `adjtimex` support and kselftest exit helpers. Risks/study notes: the test changes system-wide timekeeping state and does not restore the original TAI offset.

## `sources/bpf-next/tools/testing/selftests/timers/set-timer-lat.c`
Purpose: validates `timer_create`/`timer_settime` behavior across supported clocks, relative vs absolute timers, and periodic vs one-shot modes, with emphasis on “not early” firing and acceptable latency. Important symbols: `UNRESONABLE_LATENCY`, `clockstring()`, `sigalarm()`, `setup_timer()`, `do_timer()`, and `do_timer_oneshot()`; unsupported alarm clocks are treated as non-failures when `CAP_WAKE_ALARM` is missing. Dependencies/integration: POSIX timers, `SIGRTMAX`, `select()` for one-shot waiting, and `include/vdso/time64.h` for `NSEC_PER_SEC`. Risks/study notes: shared globals are signal-handler updated, typoed `UNRESONABLE_LATENCY` is harmless but notable, and the latency threshold is heuristic rather than architecture-calibrated.

## `sources/bpf-next/tools/testing/selftests/timers/set-tz.c`
Purpose: checks that timezone metadata passed through `settimeofday(..., &tz)` is stored and validated correctly. Important symbols: `set_tz()`, `get_tz_min()`, `get_tz_dst()`, the valid range loop from `-15*60` to `<15*60`, and explicit invalid probes beyond both ±15h and ±24h. Dependencies/integration: uses legacy timezone fields from `gettimeofday()`/`settimeofday()` and kselftest pass/fail exits. Risks/study notes: it restores the original timezone on both pass and fail, but still mutates global state during the run.

## `sources/bpf-next/tools/testing/selftests/timers/skew_consistency.c`
Purpose: stress test for asynchronous `ADJ_FREQUENCY` changes while `./inconsistency-check` runs in a child. Important symbols: `fork()`, alternating `ppm = ±500`, `tx.modes = ADJ_FREQUENCY`, and the `waitpid(..., WNOHANG)` loop. Dependencies/integration: relies on external `inconsistency-check` plus `adjtimex()`. Risks/study notes: cleanup likely intends to reset frequency but writes `tx.offset = 0` instead of `tx.freq = 0`, so the visible reset code looks suspicious.

## `sources/bpf-next/tools/testing/selftests/timers/threadtest.c`
Purpose: concurrency stress test for `clock_gettime(CLOCK_MONOTONIC)` consistency, either through a shared globally locked list or per-thread local lists. Important symbols: `checklist()`, `shared_thread()`, `independent_thread()`, `done`, `global_list`, and CLI options `-t`, `-n`, `-i`. Dependencies/integration: pthreads plus kselftest exit helpers. Risks/study notes: the monotonicity check uses `if ((b->tv_sec <= a->tv_sec) && (b->tv_nsec < a->tv_nsec))`, which misses some cross-second regressions and is weaker than a full lexicographic compare.

## `sources/bpf-next/tools/testing/selftests/timers/valid-adjtimex.c`
Purpose: validates `adjtimex` handling for frequency adjustment and `ADJ_SETOFFSET`, including valid, clamped, and invalid inputs. Important symbols: `clock_adjtime()` syscall wrapper, `validate_freq()`, `set_offset()`, `set_bad_offset()`, and the frequency tables `valid_freq`, `outofrange_freq`, `invalid_freq`. Dependencies/integration: kernel `adjtimex`/`clock_adjtime`, `include/vdso/time64.h`, and kselftest exit flow. Risks/study notes: it deliberately changes time state and frequency, only partially restores state (`freq=0`), and mixes “out of range but accepted/clamped” with “truly invalid” cases.

## `sources/bpf-next/tools/testing/selftests/tmpfs/Makefile`
Purpose: declares the tmpfs selftest build for a single generated binary, `bug-link-o-tmpfile`. Important configuration: `CFLAGS += -Wall -O2` and inclusion of `../lib.mk` for standard kselftest rules. Integration role: this file is the entry point that registers the tmpfs test with the selftests harness. Study note: minimal Makefile, so most behavior is inherited from shared selftest build logic.

## `sources/bpf-next/tools/testing/selftests/tmpfs/bug-link-o-tmpfile.c`
Purpose: regression test for tmpfs inode accounting when an `O_TMPFILE` inode is later linked with `linkat(AT_EMPTY_PATH)`. Important symbols: private mount namespace setup via `unshare(CLONE_NEWNS)`, remounting `/` private, mounting tmpfs on `/tmp` with `nr_inodes=3`, then creating/linking two tmpfiles. Dependencies/integration: requires root, mount namespace support, tmpfs, and kselftest reporting APIs. Risks/study notes: it repurposes `/tmp` inside a private mount namespace, and success is inferred from the second `openat(O_TMPFILE)` still succeeding under a very tight inode limit.

## `sources/bpf-next/tools/testing/selftests/tpm2/Makefile`
Purpose: registers TPM2 shell wrappers and extended Python tests with kselftest. Important configuration: `TEST_PROGS := test_smoke.sh test_space.sh test_async.sh` and `TEST_PROGS_EXTENDED := tpm2.py tpm2_tests.py`. Integration role: separates runnable wrappers from Python modules that the wrappers import. Study note: actual test selection and skip logic live in the shell and Python code.

## `sources/bpf-next/tools/testing/selftests/tpm2/test_async.sh`
Purpose: wrapper that skips unless both `/dev/tpm0` and `/dev/tpmrm0` exist, then runs `AsyncTest` from `tpm2_tests`. Important symbols: `ksft_skip=4` and `python3 -m unittest -v tpm2_tests.AsyncTest`. Integration role: maps Python unittest output into kselftest execution with standard skip semantics. Risk: assumes `python3` and the local module import path are usable.

## `sources/bpf-next/tools/testing/selftests/tpm2/test_smoke.sh`
Purpose: wrapper for TPM2 smoke tests, additionally verifying `tpm_version_major == 2`. Important symbols: `/sys/class/tpm/tpm0/tpm_version_major` gate and `tpm2_tests.SmokeTest`. Integration role: ensures the richer TPM2 protocol tests are only run on TPM 2.0 hardware. Risk: shell-only skip logic means failures before Python invocation are coarse-grained.

## `sources/bpf-next/tools/testing/selftests/tpm2/test_space.sh`
Purpose: wrapper for resource-manager “space” tests, requiring `/dev/tpmrm0`. Important symbols: `ksft_skip=4` and `python3 -m unittest -v tpm2_tests.SpaceTest`. Integration role: isolates tests that depend on TPM resource manager semantics from raw TPM access tests. Study note: no version check here, only device-node presence.

## `sources/bpf-next/tools/testing/selftests/tpm2/tpm2.py`
Purpose: lightweight TPM2 protocol client and data-model layer used by the Python tests to talk directly to `/dev/tpm0` or `/dev/tpmrm0`. Important symbols: large constant tables for commands/algorithms/RC decoding, exception types like `ProtocolError`, marshaling classes `AuthCommand`, `SensitiveCreate`, `Public`, and the `Client` methods for PCR operations, policy sessions, sealing/unsealing, capability enumeration, and optional nonblocking I/O. Dependencies/integration: uses raw file I/O, `struct`, `fcntl`, `select.poll`, and unittest consumers in `tpm2_tests.py`; it is effectively the ABI surface under test. Risks/study notes: `UnknownAlgorithmIdError.__str__` and similar methods reference bare names (`alg`, `name`) instead of `self.*`, so those error paths are buggy; packet parsing is manual and assumes well-formed TPM responses.

## `sources/bpf-next/tools/testing/selftests/tpm2/tpm2_tests.py`
Purpose: unittest suite covering basic seal/unseal, policy PCR behavior, error propagation, resource-manager spaces, and nonblocking TPM access. Important symbols: `SmokeTest`, `SpaceTest`, `AsyncTest`, helper `determine_bank_alg()`, and explicit RC assertions such as `TPM2_RC_AUTH_FAIL`, `TPM2_RC_POLICY_FAIL`, and layered `TPM2_RC_COMMAND_CODE | TSS2_RESMGR_TPM_RC_LAYER`. Dependencies/integration: imports `tpm2.Client`, uses direct access to `client.tpm` for partial-read/write edge cases, and is invoked by the shell wrappers. Risks/study notes: tests mutate PCRs and lockout-related state, rely on real TPM behavior, and contain broad `except:` blocks that can hide unexpected failure modes before final assertions.

## `sources/bpf-next/tools/testing/selftests/tty/Makefile`
Purpose: builds two TTY selftests and links `tty_tiocsti_test` against `libcap`. Important configuration: `TEST_GEN_PROGS := tty_tstamp_update tty_tiocsti_test`, global `LDLIBS += -lcap`, and an explicit target-specific `LDLIBS` line for `tty_tiocsti_test`. Integration role: standard selftest build file with one extra library dependency. Study note: both global and target-specific `-lcap` are present; redundant but harmless.

## `sources/bpf-next/tools/testing/selftests/tty/tty_tiocsti_test.c`
Purpose: exhaustive kselftest-harness matrix for `TIOCSTI` behavior across controlling-terminal state, `legacy_tiocsti` sysctl, capability presence, and SCM_RIGHTS FD passing. Important symbols: `FIXTURE(tiocsti)`, many `FIXTURE_VARIANT_ADD(...)` cases, privilege helpers `has_cap_sys_admin()`/`drop_all_privs()`, sysctl accessors for `/proc/sys/dev/tty/legacy_tiocsti`, and the two execution paths `run_basic_tiocsti_test()` and `run_fdpass_tiocsti_test()`. Dependencies/integration: depends on PTYs, libcap, `prctl(PR_SET_NO_NEW_PRIVS)`, kselftest harness macros, and kernel `tiocsti()` semantics. Risks/study notes: it assumes UID/GID 1000 exist for privilege dropping, modifies a global sysctl and restores it in teardown, and intentionally demonstrates the opener-vs-current-credentials security property.

## `sources/bpf-next/tools/testing/selftests/tty/tty_tstamp_update.c`
Purpose: verifies that writing to `/dev/tty` updates timestamps on the underlying terminal device inode. Important symbols: `tty_valid()`, `write_dev_tty()`, `readlink("/proc/self/fd/0")`, pre/post `stat()`, and the 10-second sleep to exceed kernel timestamp update granularity. Dependencies/integration: uses kselftest reporting APIs and assumes stdin is a real `/dev/tty*` or `/dev/pts*` path. Risks/study notes: skips when launched without a valid tty, and only compares second-resolution fields, not nanoseconds.

## `sources/bpf-next/tools/testing/selftests/turbostat/added_perf_counters.py`
Purpose: validates that `turbostat --add perf/...` exposes expected extra columns for accessible perf counters, both normal and `--debug` modes. Important symbols: `PerfCounterInfo`, `PERF_COUNTERS_CANDIDATES`, `check_perf_access()`, `gen_user_friendly_cmdline()`, `check_columns_or_fail()`, and synthesized turbostat `--add` IDs keyed by scope/type/name. Dependencies/integration: external `perf`, `turbostat`, and `timeout` binaries; uses `subprocess.run` and checks header rows only. Risks/study notes: accessibility is inferred by trial `perf stat`, partial hardware support downgrades coverage to a warning, and `pread` is imported but unused.

## `sources/bpf-next/tools/testing/selftests/turbostat/defcolumns.py`
Purpose: compares `turbostat` default header columns against the columns reported by `turbostat --list`, accounting for debug-only fields. Important symbols: `expected_columns_debug`, `expected_columns`, `timeout_argv`, and the two runs with and without `--debug`. Dependencies/integration: requires `turbostat` and `timeout`; it treats the first stdout line as authoritative schema. Risks/study notes: header normalization is string-based and assumes `--list` ordering matches runtime output ordering.

## `sources/bpf-next/tools/testing/selftests/turbostat/smi_aperf_mperf.py`
Purpose: checks that selected derived turbostat columns (`SMI`, `Avg_MHz`, `Busy%`, `Bzy_MHz`, optionally `IPC`) work under MSR-backed and perf-backed collection modes. Important symbols: `check_perf_access()`, `check_msr_access()`, `turbostat_counter_source_opts` with `--no-perf`/`--no-msr`, and `EXPECTED_COLUMNS_DEBUG_DEFAULT`. Dependencies/integration: requires `turbostat`, `timeout`, optionally `/dev/cpu/*/msr`, and optionally `perf`; it probes capabilities before running. Risks/study notes: CPU selection via `sched_getcpu()` through `ctypes.CDLL(None)` is intentionally hacky, and coverage shrinks dynamically when access paths are unavailable.

## `sources/bpf-next/tools/testing/selftests/ublk/Makefile`
Purpose: builds the `kublk` userspace server plus `metadata_size`, registers a large shell test suite, and provides convenience targets for grouped or parallel test execution. Important configuration: `LDLIBS += -lpthread -lm -luring`, `TEST_GEN_PROGS_EXTENDED = kublk metadata_size`, `STANDALONE_UTILS := metadata_size.c`, and dynamic `run_<group>` generation from `TEST_PROGS`. Integration role: central build/orchestration file for the ublk selftest subsystem. Risks/study notes: grouped parallel runs use `xargs -P ... || true`, so target exit behavior is intentionally loose outside normal kselftest TAP mode.

## `sources/bpf-next/tools/testing/selftests/ublk/batch.c`
Purpose: implements userspace support for `UBLK_F_BATCH_IO`, including commit-buffer allocation, multishot fetch buffering, queue/thread mapping helpers, and completion handling for prep/fetch/commit command families. Important symbols: commit buffer helpers (`ublk_alloc_commit_buf`, `ublk_get_commit_buf`), sizing logic (`ublk_commit_elem_buf_size`, `ublk_commit_buf_size`), fetch setup with `io_uring_setup_buf_ring`, `ublk_batch_prepare()`, `ublk_batch_start_fetch()`, `ublk_batch_complete_io()`, and `ublk_batch_setup_map()`. Dependencies/integration: tightly coupled to `kublk.h` thread/queue state, `allocator_*` helpers from unseen utilities, and ublk batch ioctl encodings. Risks/study notes: correctness depends on `q_map`/local queue indexing staying consistent, buffer residency is optimized with `mlock`, and error paths in allocation routines must keep commit/fetch resources balanced.

## `sources/bpf-next/tools/testing/selftests/ublk/common.c`
Purpose: shared backing-file open/close logic for targets that emulate storage with files or block devices. Important symbols: `backing_file_tgt_init()` opens each configured path, optionally with `O_DIRECT`, and records sizes via `fstat` or `BLKGETSIZE64`; `backing_file_tgt_deinit()` fsyncs/closes registered backing fds. Dependencies/integration: used by `loop` and `stripe` targets through `kublk.h`. Risks/study notes: on some error branches it returns without closing all earlier opened files, so callers depend on higher-level teardown to avoid leaks.

## `sources/bpf-next/tools/testing/selftests/ublk/fault_inject.c`
Purpose: synthetic ublk target for failure-path tests, currently acting like a null block device with configurable completion delay or deliberate death during fetch. Important symbols: `fi_opts`, `ublk_fault_inject_tgt_init()`, `ublk_fault_inject_pre_fetch_io()` killing the process before tag 1 fetch completes, `ublk_fault_inject_queue_io()` using `io_uring_prep_timeout`, and long options `--delay_us`/`--die_during_fetch`. Dependencies/integration: plugs into the target ops table in `kublk.c` and is used heavily by recovery/teardown shell tests. Risks/study notes: behavior is intentionally hostile; `raise(SIGKILL)` makes cleanup kernel-driven and is meant to expose teardown corner cases.

## `sources/bpf-next/tools/testing/selftests/ublk/file_backed.c`
Purpose: implements the `loop` target, translating ublk read/write/flush requests into io_uring operations on backing files, with support for zero-copy, auto buffer registration, shared-memory zero-copy, user-copy mode, and integrity metadata I/O. Important symbols: `ublk_to_uring_op()`, `loop_queue_tgt_rw_io()`, `loop_queue_shmem_zc_io()`, `ublk_loop_io_done()`, `ublk_loop_tgt_init()`, and `ublk_loop_memset_file()` for initializing PI metadata. Dependencies/integration: uses `backing_file_tgt_init()`, shared-memory globals from `kublk.c`, and integrity helpers from `kublk.h`; this is the main realistic storage backend in the suite. Risks/study notes: multiple I/O modes share the same completion path, so `user_data` packing and `tgt_ios` accounting are critical; integrity mode assumes the second backing file sizing convention is correct.

## `sources/bpf-next/tools/testing/selftests/ublk/kublk.c`
Purpose: main userspace ublk control daemon and CLI, covering device lifecycle, io_uring-based queue servicing, target dispatch, recovery, quiesce, size updates, feature listing, and shared-memory registration. Important symbols: target registry `tgt_ops_list`, control command wrappers `ublk_ctrl_*`, queue/thread init paths, I/O engine helpers (`ublk_queue_io_cmd`, `ublk_handle_cqe`, `ublk_process_io`), daemon startup in `ublk_start_daemon()`, SCM_RIGHTS-based shared-memory listener, and CLI command handlers in `main()`. Dependencies/integration: central integration point for all ublk target modules and tests; it depends on `/dev/ublk-control`, `/dev/ublkcN`, liburing, pthreads, eventfd/shared-memory IPC, and many UAPI flags. Risks/study notes: this file carries most ABI-sensitive logic, especially `user_data` bit packing, per-thread queue mapping, and startup/shutdown ordering; shared-memory registration has two code paths (`sock` and hugepage file) that must stay coherent.

## `sources/bpf-next/tools/testing/selftests/ublk/kublk.h`
Purpose: internal ABI and utility header for the ublk selftest server, defining core structs, flags, helpers, and target interfaces. Important symbols: `dev_ctx`, `ublk_io`, `ublk_tgt_ops`, `ublk_queue`, `ublk_thread`, `ublk_dev`, data-path flags like `UBLKS_IO_*`, batch helpers, integrity helpers, and `build_user_data()`/decode helpers that encode tag/op/qid/target bits into CQE userdata. Dependencies/integration: includes `linux/ublk_cmd.h`, liburing, and shared utilities; every ublk C file depends on it. Risks/study notes: many invariants are encoded only via inline helpers/asserts, so changes to queue counts, op-number widths, or userdata layout are high-risk.

## `sources/bpf-next/tools/testing/selftests/ublk/metadata_size.c`
Purpose: small standalone utility to query logical block metadata capability via `FS_IOC_GETLBMD_CAP`. Important symbols: `struct logical_block_metadata_cap cap`, `ioctl(fd, FS_IOC_GETLBMD_CAP, &cap)`, and the three printed fields `lbmd_size`, `lbmd_pi_offset`, `lbmd_pi_size`. Dependencies/integration: used by shell helpers in `test_common.sh` to validate integrity-related device configuration. Risks/study notes: pure inspection tool; no kselftest wrapper around it.

## `sources/bpf-next/tools/testing/selftests/ublk/null.c`
Purpose: implements the `null` target, completing I/O without backing storage and using io_uring NOP injection to emulate success for zero-copy paths. Important symbols: `ublk_null_tgt_init()`, `__setup_nop_io()`, `null_queue_zc_io()`, `null_queue_auto_zc_io()`, `ublk_null_io_done()`, and `ublk_null_buf_index()` which intentionally returns an invalid index to exercise auto-ZC fallback. Dependencies/integration: used by many generic, recovery, and integrity tests because it has minimal external requirements. Risks/study notes: correctness relies on synthetic CQE results matching requested byte counts; the fallback hook is explicitly test-oriented rather than production-like.

## `sources/bpf-next/tools/testing/selftests/ublk/stripe.c`
Purpose: implements a striped target across multiple backing files, splitting logical requests into per-file `iovec` fragments and issuing multiple io_uring operations. Important symbols: `stripe_conf`, `stripe_array`, `calculate_stripe_array()`, `stripe_queue_tgt_rw_io()`, `handle_flush()`, and CLI parsing for `--chunk_size`. Dependencies/integration: uses `backing_file_tgt_init()` and the shared target interface; it is the multi-backend stress case in the suite. Risks/study notes: fragmentation math is central and byte/sector conversions are manual, so off-by-one or short-I/O handling is the main area to study.

## `sources/bpf-next/tools/testing/selftests/ublk/test_batch_01.sh`
Purpose: smoke test for `UBLK_F_BATCH_IO` on both `loop` and `stripe` targets, verifying basic mkfs/mount behavior. Important symbols: `_have_feature "BATCH_IO"`, `_add_ublk_dev -t loop -q 2 -b`, and a second `stripe` device with `--auto_zc`. Dependencies/integration: relies on `test_common.sh` helpers, root privileges, and the `kublk` binary. Study note: it covers two target types to ensure batch mode integrates beyond the null path.

## `sources/bpf-next/tools/testing/selftests/ublk/test_batch_02.sh`
Purpose: exercises batch mode when thread count exceeds queue count (`--nthreads 4 -q 1`) under fio load. Important symbols: feature/program skip checks, `_add_ublk_dev -t loop -q 1 --nthreads 4`, and a multijob fio workload. Integration role: validates queue-to-thread mapping logic implemented in `batch.c`. Risk: success is workload-only; it does not inspect distribution or internal batch counters.

## `sources/bpf-next/tools/testing/selftests/ublk/test_batch_03.sh`
Purpose: complements the previous test with the inverse mapping, one thread servicing four queues (`--nthreads 1 -q 4`). Important symbols: `_add_ublk_dev -t loop -q 4 --nthreads 1` and the same fio workload shape. Integration role: hits the other major branch of `ublk_batch_setup_map()`. Study note: again this is a behavioral liveness test rather than a structural assertion test.

## `sources/bpf-next/tools/testing/selftests/ublk/test_common.sh`
Purpose: shared shell library for almost all ublk tests, providing environment setup, skip logic, backfile management, device add/delete/recover helpers, fio wrappers, and cleanup. Important symbols: `_prep_test`, `_create_ublk_dev`, `_add_ublk_dev`, `_recover_ublk_dev`, `_cleanup_test`, `run_io_and_remove`, `run_io_and_recover`, `UBLK_PROG`, and `UBLK_SKIP_CODE=4`. Dependencies/integration: assumes `kublk`, `metadata_size`, udev, fio, and root access depending on the path; this is the orchestration layer that turns the C server into kselftests. Risks/study notes: many helpers parse human-readable `kublk list` output with `grep|awk`, so output format changes can silently break the shell suite.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_02.sh`
Purpose: checks that multiqueue null-target dispatch does not reorder sequential writes, using bpftrace to observe events. Important symbols: `trace/seq_io.bt`, `_get_disk_dev_t`, readiness polling for `BPFTRACE_READY`, and a pinned fio sequential write job. Integration role: cross-validates userspace/server ordering against kernel-visible behavior. Risk: heavily depends on the external BPF script and bpftrace startup timing.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_03.sh`
Purpose: validates exported queue limits for zero-copy null devices through sysfs. Important symbols: `dma_alignment`, `max_segments`, and `max_segment_size` under `/sys/block/ublkb<id>/queue`. Integration role: ties `null.c` parameter setup to block-layer-visible configuration. Study note: simple but ABI-relevant because these values reflect what consumers will program against.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_06.sh`
Purpose: ensures killing a fault-inject daemon with one outstanding delayed I/O leads to quick user-visible failure rather than a long timeout. Important symbols: `--delay_us 2000000`, background `dd`, `__ublk_kill_daemon`, and elapsed-time assertion `< 5s`. Integration role: specifically targets teardown/error propagation semantics. Risk: timing-based threshold may be noisy on overloaded systems.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_07.sh`
Purpose: validates `UBLK_F_NEED_GET_DATA` with the loop target under fio verification and filesystem mount/unmount. Important symbols: `_add_ublk_dev -t loop -q 2 -g`, `_run_fio_verify_io`, and `_mkfs_mount_test`. Integration role: covers the `UBLK_IO_RES_NEED_GET_DATA` branch in `kublk.c`. Study note: combines data-path correctness and basic filesystem behavior in one script.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_08.sh`
Purpose: tests `UBLK_F_AUTO_BUF_REG` on loop and stripe targets with mkfs/mount success as the acceptance criterion. Important symbols: `_have_feature "AUTO_BUF_REG"`, `--auto_zc`, and two target instantiations. Integration role: verifies the server-side auto-registration path beyond the null target. Risk: functional coverage is broad but shallow; it does not directly assert buffer registration behavior.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_09.sh`
Purpose: exercises auto buffer registration fallback on the null target under fio load. Important symbols: `_add_ublk_dev -t null -z --auto_zc --auto_zc_fallback`. Integration role: pairs with `ublk_null_buf_index()` intentionally returning invalid indices to force the fallback path. Study note: this is the explicit regression test for the fallback mechanism.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_10.sh`
Purpose: validates runtime size updates through the `update_size` CLI. Important symbols: `_have_feature "UPDATE_SIZE"`, `_get_disk_size`, `${UBLK_PROG} update_size -n ... -s ...`, and post-update size re-read. Integration role: covers the control path `UBLK_U_CMD_UPDATE_SIZE`. Risk: only checks observable capacity, not in-flight I/O behavior around resizing.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_12.sh`
Purpose: verifies `--per_io_tasks` spreads imbalanced I/O across all server threads, using bpftrace to count activity per TID. Important symbols: `NTHREADS=6`, `_add_ublk_dev -t null -q 4 -d 16 --nthreads $NTHREADS --per_io_tasks`, `trace/count_ios_per_tid.bt`, and a CPU-pinned fio workload. Integration role: checks the alternate fetch submission policy in `kublk.c`. Risk: it only asserts every thread handled some I/O, not fairness.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_13.sh`
Purpose: ensures the `kublk features` output fully names all kernel feature bits visible to the test suite. Important symbols: `grep -q unknown` against `${UBLK_PROG} features`. Integration role: protects the `feat_map` table in `kublk.c` from drifting behind new kernel feature additions. Study note: the script explicitly treats newer kernels with unknown features as expected failure scenarios for old test suites.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_16.sh`
Purpose: tests safe-stop semantics, expecting success on idle devices and failure on devices with active openers. Important symbols: `_have_feature "SAFE_STOP_DEV"`, `${UBLK_PROG} stop --safe`, and a background `dd` to keep the device busy. Integration role: validates `UBLK_U_CMD_TRY_STOP_DEV` behavior exposed by the CLI. Risk: opener timing is based on a short sleep and could be sensitive on slow systems.

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_17.sh`
Purpose: regression test for cleanup after a recovery attempt that dies mid-fetch. Important symbols: initial `_add_ublk_dev -t fault_inject -r 1`, `__ublk_kill_daemon ... QUIESCED`, recovery with `--die_during_fetch 1`, and expected exit code `137`. Integration role: targets a hard teardown corner case in recovery state machines. Risk: success is partly defined by non-hanging delete behavior rather than a precise internal state check.

## `sources/bpf-next/tools/testing/selftests/ublk/test_integrity_01.sh`
Purpose: checks that integrity metadata configuration is surfaced correctly through block-layer capability ioctls and sysfs. Important symbols: helper `_check_value`, device setups with `--metadata_size`, `--integrity_capable`, `--integrity_reftag`, `--csum_type`, `--tag_size`, and comparisons against `/sys/block/.../integrity/*`. Integration role: validates `ublk_set_integrity_params()` and related null-target parameter plumbing. Study note: mostly a configuration ABI test, not an I/O correctness test.

## `sources/bpf-next/tools/testing/selftests/ublk/test_integrity_02.sh`
Purpose: end-to-end integrity test for a loop device with separate data and metadata backing files, including expected failures when reftag, data, or apptag are corrupted. Important symbols: `fio` with `--md_per_io_size`, `--pi_chk`, `--pi_act 0`, corruption via `dd` into backing files, and expected error message regexes. Dependencies/integration: couples loop-target integrity support, fio’s PI features, and backing-file layout assumptions. Risks/study notes: message matching is exact-string based and therefore sensitive to fio/kernel wording changes.

## `sources/bpf-next/tools/testing/selftests/ublk/test_integrity_03.sh`
Purpose: similar end-to-end integrity test, but for automatic integrity handling with NVMe-style CRC metadata and plain libaio fio access. Important symbols: `--metadata_size 64 --pi_offset 48 --csum_type nvme`, corruption helpers, and the generic expected error string `Invalid or incomplete multibyte or wide character: read offset=0`. Integration role: covers a different checksum/PI format path than `test_integrity_02.sh`. Risk: the expected fio stderr text is especially brittle and indirect.

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_01.sh`
Purpose: basic loop-target write/verify workload using fio. Important symbols: `_create_backfile`, `_add_ublk_dev -t loop`, and `_run_fio_verify_io`. Integration role: baseline functional test for the file-backed target. Study note: this is the simplest correctness test for normal buffered data path.

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_02.sh`
Purpose: loop-target filesystem smoke test via mkfs, mount, and umount. Important symbols: `_mkfs_mount_test /dev/ublkb<id>`. Integration role: verifies the loop target is usable as a filesystem block device. Risk: only ext4 is exercised here.

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_03.sh`
Purpose: write/verify test for loop target in zero-copy mode. Important symbols: `_add_ublk_dev -t loop -z`. Integration role: validates `file_backed.c` zero-copy path with fio data verification. Study note: same workload as `test_loop_01.sh`, but through the buffer registration path.

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_04.sh`
Purpose: filesystem smoke test for loop target with zero-copy enabled. Important symbols: `_add_ublk_dev -t loop -z` plus `_mkfs_mount_test`. Integration role: checks zero-copy mode stays compatible with normal filesystem operations. Risk: coverage is still limited to mountability, not stress.

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_05.sh`
Purpose: loop-target fio verification with two hardware queues. Important symbols: `_add_ublk_dev -q 2 -t loop`. Integration role: baseline multiqueue coverage for the loop backend. Study note: useful when isolating queue-scaling regressions from copy-mode regressions.

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_06.sh`
Purpose: loop-target write/verify test in user-copy mode. Important symbols: `_add_ublk_dev -t loop -u`. Integration role: exercises the `ublk_user_copy()` path in `kublk.c`. Risk: data copying is chunked in userspace, so this test is the main direct validation of that logic.

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_07.sh`
Purpose: filesystem smoke test for loop target in user-copy mode. Important symbols: `_add_ublk_dev -t loop -u` and `_mkfs_mount_test`. Integration role: ensures the user-copy path is sufficiently complete for filesystem workloads. Study note: pairs naturally with `test_loop_06.sh`.

## `sources/bpf-next/tools/testing/selftests/ublk/test_null_01.sh`
Purpose: basic fio read/write load test against the null target. Important symbols: `_add_ublk_dev -t null` and a simple fio job. Integration role: baseline liveness/correctness test for the simplest target. Study note: because null completion is synthetic, failures here usually point to server/control-path issues.

## `sources/bpf-next/tools/testing/selftests/ublk/test_null_02.sh`
Purpose: null-target basic I/O test with zero-copy enabled. Important symbols: `_add_ublk_dev -t null -z`. Integration role: validates the NOP-based zero-copy emulation path in `null.c`. Risk: workload checks only process exit status, not data semantics.

## `sources/bpf-next/tools/testing/selftests/ublk/test_null_03.sh`
Purpose: null-target basic I/O test with user-copy enabled. Important symbols: `_add_ublk_dev -t null -u`. Integration role: covers interaction between the null target and `UBLK_F_USER_COPY`. Study note: useful for narrowing issues to copy-mode plumbing independent of backing storage.

## `sources/bpf-next/tools/testing/selftests/ublk/test_part_01.sh`
Purpose: verifies automatic partition scanning and the `--no_auto_part_scan` feature, including manual reread via `blockdev --rereadpt`. Important symbols: `format_backing_file()` using a temporary loop-backed ublk device plus `sfdisk`, `test_auto_part_scan()`, and `test_no_auto_part_scan()`. Integration role: checks CLI flag plumbing and visible `/dev/ublkbXpY` partition node behavior. Risks/study notes: depends on udev settling and external partitioning tools.

## `sources/bpf-next/tools/testing/selftests/ublk/test_part_02.sh`
Purpose: regression test ensuring async partition scanning does not hang device teardown, both with and without recovery support. Important symbols: `fault_inject` target with `--delay_us 60000000`, `_add_ublk_dev_no_settle`, `_ublk_sleep`, and expected states `DEAD` or `QUIESCED` after daemon kill. Integration role: targets a partition-scan/teardown interaction, not ordinary I/O correctness. Risk: timing-based sequencing is deliberate and may be environment-sensitive.

## `sources/bpf-next/tools/testing/selftests/ublk/test_recover_01.sh`
Purpose: broad recovery test matrix for null, loop, and stripe targets in normal copy mode, including regular, batch, and reissue recovery variants. Important symbols: `ublk_run_recover_test()`, `run_io_and_recover 256M "kill_daemon"`, and the sets of backgrounded invocations with `-r 1`, `-b`, and `-i 1`. Integration role: main end-to-end validation of recovery support across targets. Study note: parallel background execution increases coverage but can complicate failure attribution.

## `sources/bpf-next/tools/testing/selftests/ublk/test_recover_02.sh`
Purpose: recovery test matrix equivalent to `test_recover_01.sh`, but for zero-copy mode. Important symbols: `_have_feature "ZERO_COPY"` and `-z` added to all target invocations. Integration role: validates recovery when registered-buffer state is involved. Risk: combines multiple moving parts, so failures may stem from either recovery or zero-copy resource cleanup.

## `sources/bpf-next/tools/testing/selftests/ublk/test_recover_03.sh`
Purpose: tests quiesce-based recovery rather than hard daemon death, across null, loop, and stripe targets. Important symbols: `_have_feature "QUIESCE"`, `run_io_and_recover ... "quiesce_dev"`, and variants with `-i 1`. Integration role: covers `UBLK_U_CMD_QUIESCE_DEV` and resumed service semantics. Study note: no batch or zero-copy variants here; scope is quiesce state machine correctness.

## `sources/bpf-next/tools/testing/selftests/ublk/test_recover_04.sh`
Purpose: recovery test matrix for user-copy mode across null, loop, and stripe targets. Important symbols: `-u` on all invocations and the same `kill_daemon` recovery helper path as other recovery scripts. Integration role: ensures the user-copy data path survives daemon restart and request replay/reissue scenarios. Risk: as with the zero-copy suite, failures can mix copy-mode and recovery bugs.
