## `sources/lttng-tools/tests/regression/tools/client/test_warn_on_shm_too_small.py`
- Purpose: regression test for CLI warning emission when a session’s shared-memory mount is smaller than the estimated buffer requirement.
- Key flow: `test_shm_warning()` mounts a temporary `tmpfs` at 64 MiB, derives `subbuf_size` from `target_usage_mib / ncpus / nchannels / 2`, creates sessions/channels through `lttngtest.LTTngClient`, starts tracing with `_run_cmd("start ...")`, and checks whether `"Warning"` appears on stderr.
- Dependencies: root privileges, `mount`/`umount`, Python `os.cpu_count()`, and `lttngtest.lttngctl` enums for buffer allocation/sharing policy.
- Integration role: exercises the client-side sizing heuristic against combinations of snapshot mode, channel count, and `PerCPU` vs `PerChannel` allocation.
- Risks: typo `tag.diagnostic(subbuf_size)` would raise if a computed sub-buffer size is not a power of two; `subbuf_size` is formatted as `"{}M"` although computation starts from MiB arithmetic and may become large after `PerChannel` adjustment; direct use of private `_run_cmd()` ties the test to harness internals.
- Study note: the `tests` matrix encodes the expected threshold behavior; that matrix is the real spec here.

## `sources/lttng-tools/tests/regression/tools/config-directory/test_config.py.in`
- Purpose: verifies path resolution for sessiond/relayd/consumer/liblttng-ctl runtime artifacts under default and overridden `LTTNG_HOME`, `LTTNG_RUNDIR`, and `LTTNG_UST_CTL_PATH`.
- Important data: `DEFAULT_SUBSTITUTIONS`, `DEFAULT_EXPECTED_PATHS`, and `tests` define the configuration matrix; `MissingDict` allows iterative `.format_map()` expansion of nested placeholders.
- Key logic: `test_config_and_socket_paths()` starts a tracing session, optionally enables kernel tracing, runs a test app, and then validates each expected path as `file`, `socket`, `directory`, or Linux `/dev/shm` object.
- Dependencies: `pwd`, `platform`, `stat`, `tempfile`, `lttngtest`, and an active test environment with sessiond/relayd.
- Integration role: this is a system-layout contract test for multiple daemons plus liblttng-ust naming conventions.
- Risks: mutable dictionaries are updated in place (`substitutions.update(...)`), so deep-copy discipline matters; 32-bit key typo `ustconsumerd32_healh_unix_sock_path` suggests low coverage on that branch; `os.system("find ...")` is debug-only noise.
- Study note: `.in` means build-time substitution for `@LTTNG_SYSTEM_RUNDIR@`.

## `sources/lttng-tools/tests/regression/tools/context/test_ust.py`
- Purpose: validates that selected UST common-context fields exist in produced traces and carry expected values.
- Important symbols: `context_trace_field_name()`, `trace_stream_class_has_context_field_in_event_context()`, `trace_events_have_context_value()`, and `test_static_context()`.
- Dependencies: `bt2` for trace inspection, `lttngtest` context/event-rule classes, and the wait-trace test application.
- Integration role: bridges session configuration (`channel.add_context`) to actual CTF event common context in the recorded trace.
- Risks: `assert len(trace_class)` only checks non-empty, not “exactly one stream class” as the comment claims; Java application context is only validated against `{}` and not a richer value; top-level script structure means import executes tests immediately.
- Study note: this file is a good map of how the test harness exposes UST context types.

## `sources/lttng-tools/tests/regression/tools/filtering/gen-ust-events.c`
- Purpose: emits repeatable UST tracepoints with scalar, array, string, sequence, float, and blob payloads for filtering/capture tests.
- Important symbols: `tracepoint(tp, tptest, ...)`, `tracepoint(tp, tptest_blob, ...)`, `nr_iter`, `nr_usec`, and the prebuilt payload arrays.
- Dependencies: `tp.h` tracepoint provider definitions, libc networking helpers for `htonl()`, and LTTng-UST tracepoint machinery.
- Integration role: canonical event generator consumed by filtering, notification-capture, and trace-validation tests.
- Risks: comment says “Generate 30 events” but default is `100`; command-line parsing is minimal (`atoi` only); payload shapes must stay aligned with validators elsewhere.
- Study note: the wire-visible schema is defined in `tp.h`, while this file fixes the runtime values.

## `sources/lttng-tools/tests/regression/tools/filtering/tp.c`
- Purpose: instantiates the tracepoint provider probes declared in `tp.h`.
- Important symbol: `TRACEPOINT_CREATE_PROBES` before including `tp.h`.
- Dependencies: the LTTng tracepoint code-generation model.
- Integration role: build companion TU required so `gen-ust-events.c` can link concrete probe definitions.
- Risks: essentially none beyond provider/header mismatch.
- Study note: this is standard LTTng-UST provider boilerplate.

## `sources/lttng-tools/tests/regression/tools/filtering/tp.h`
- Purpose: declares the `tp` tracepoint provider and the event field schema used by multiple regression tests.
- Important symbols: `TRACEPOINT_EVENT(tp, tptest, ...)` and `TRACEPOINT_EVENT(tp, tptest_blob, ...)`; field coverage includes integers, network-endian integers, arrays, sequences, strings, floats, and fixed/variable-length blobs with/without media type.
- Dependencies: `<lttng/tracepoint.h>` and `<lttng/tracepoint-event.h>`.
- Integration role: ABI/schema source for tests that validate filtering, notification capture descriptors, and blob handling.
- Risks: comments explicitly avoid changing `tptest` to preserve older tests; field names here are hard-coded in validators elsewhere.
- Study note: `TRACEPOINT_INCLUDE "./tp.h"` is part of the multi-read pattern required by generated probe code.

## `sources/lttng-tools/tests/regression/tools/health/health_check.c`
- Purpose: standalone health-query client for sessiond, consumerd, and optionally relayd.
- Important symbols: `check_component()`, `check_sessiond()`, `check_consumerd()`, `check_relayd()`, and `--relayd-path=...`.
- Dependencies: `lttng/health.h` public API and daemon-specific health endpoints.
- Integration role: used by shell tests to turn daemon health states into exit codes and human-readable thread failure messages.
- Risks: `status |= ...` in `main()` collapses detailed failures into a bitwise aggregate; consumer thread names are indexed by enum order and must stay synchronized with the library.
- Study note: `ok_if_not_running` distinguishes “component absent” from “component unhealthy”.

## `sources/lttng-tools/tests/regression/tools/health/health_fail.c`
- Purpose: exported testpoint overrides that force specific daemon health hooks to report failure when matching environment variables are set.
- Important symbols: many `__testpoint_*` functions plus shared `check_env_var()`.
- Dependencies: `LTTNG_EXPORT` visibility, preload-based testpoint injection, and daemon code that calls these hooks.
- Integration role: fault-injection library for health regression tests.
- Risks: behavior is binary and environment-driven only; unused includes (`pthread.h`, `urcu.h`) suggest copied scaffold rather than minimal code.
- Study note: each function’s environment variable name documents the daemon thread it targets.

## `sources/lttng-tools/tests/regression/tools/health/health_stall.c`
- Purpose: testpoint override library that stalls targeted daemon threads for `STALL_TIME` seconds instead of returning failure immediately.
- Important symbols: `STALL_TIME`, `do_stall()`, and the same `__testpoint_*` surface as `health_fail.c`.
- Dependencies: preload injection and thread health timeout behavior in the daemons.
- Integration role: simulates hung threads so `health_check` can detect “not responding” states.
- Risks: long fixed stall time can slow suites substantially; identical environment-driven model means concurrent tests must isolate env carefully.
- Study note: unlike `health_fail.c`, these hooks return `0` after sleeping, so the failure signal is purely liveness-based.

## `sources/lttng-tools/tests/regression/tools/health/test_health.sh`
- Purpose: orchestration script for health-failure/stall scenarios across sessiond, consumerd, and relayd threads.
- Important symbols/config: `THREAD`, `ERROR_STRING`, `TEST_CONSUMERD`, `TEST_RELAYD`, `SLEEP_TIME`, `HEALTH_CHECK_BIN`, and `report_errors()/test_health()`.
- Dependencies: `utils.sh` harness helpers, `LD_PRELOAD`ed testpoint library, environment variables consumed by `health_fail.c`/`health_stall.c`, and the `health_check` binary.
- Integration role: end-to-end test driver verifying daemon health reporting under injected faults.
- Risks: several TODO-covered threads are intentionally untested; many checks are grep-based string matches, so message wording is effectively part of the test ABI; teardown tolerates some daemon failures, which can hide cleanup issues.
- Study note: `LTTNG_NETWORK_SOCKET_TIMEOUT=5` is reduced specifically to make relayd health detection happen faster.

## `sources/lttng-tools/tests/regression/tools/live/live_test.cpp`
- Purpose: low-level protocol test for the lttng-live relay/viewer ABI over TCP.
- Important symbols: `connect_viewer()`, `establish_connection()`, `list_sessions()`, `create_viewer_session()`, `attach_session()`, `get_metadata()`, `get_next_index()`, `get_data_packet()`, and `detach_viewer_session()`.
- Dependencies: `lttng-viewer-abi.hpp`, endian helpers, sockets, TAP, and relayd running on port `5344`.
- Integration role: directly exercises viewer protocol framing, reply parsing, metadata retrieval, stream enumeration, and packet fetch without going through Babeltrace.
- Risks: global mutable session state, hard-coded port, IPv4-only connection hints, and mixed-width formatting (`%d` for 64-bit-derived values) make it brittle; retry loops are simple and can still fail on timing.
- Study note: `list_sessions()` explicitly targets protocol 2.15 variable-length session records.

## `sources/lttng-tools/tests/regression/tools/live/test_early_inactive_app.py`
- Purpose: verifies that a live viewer does not hang when a traced UST app emitted events before session creation and then went inactive.
- Important flow: optionally creates a dummy user for `PerUID`, runs an “early” app to completion of tracing, starts a live session/viewer, runs a second app, then waits for exactly 10 received events.
- Dependencies: `lttngtest` live viewer wrapper, relayd/sessiond, destructive-test permission for dummy-user creation.
- Integration role: regression coverage for stream discovery and inactive-stream handling in live mode.
- Risks: polling on `len(viewer.messages) < 10` has no explicit timeout; exact-count assertion assumes only the late app contributes visible events.
- Study note: contrast this with `test_new_viewer_does_not_see_old_events.py`, which explores the same visibility rule more systematically.

## `sources/lttng-tools/tests/regression/tools/live/test_high_latency.py`
- Purpose: regression test for hangs when recreating live sessions after destroying one in a high-latency multi-user setup.
- Important symbols: `create_interfaces()`, `set_delay()`, `time_function()`, and `test()` which uses two network namespaces and `tc netem delay`.
- Dependencies: root, Python 3.12 `os.setns()`/`os.unshare()`, `ip`, `tc`, destructive-test permission, relayd/sessiond launch internals, and dummy-user support.
- Integration role: injects real network latency between sessiond and relayd to reproduce a timing-sensitive destroy/recreate bug.
- Risks: directly mutates `test_env._relayd` and `test_env._sessiond`; namespace switching in-process is fragile; `kwargs=dict()` default is mutable; cleanup exceptions from context managers can obscure original failures.
- Study note: command-time assertions are the core outcome, not trace correctness.

## `sources/lttng-tools/tests/regression/tools/live/test_list_sessions.py`
- Purpose: ensures Babeltrace 2 can list live sessions and report the correct trace format string.
- Important symbols: `_create_session()`, `_verify_session()`, and the `bt2.QueryExecutor(..., "sessions", params={"url": ...})` call against the `ctf` plugin’s `lttng-live` source.
- Dependencies: `bt2 >= 2.1.0`, relayd/sessiond, and `lttngtest.TraceFormat`.
- Integration role: cross-validates relayd’s live session listing metadata against both CTF 1.8 and CTF 2 sessions.
- Risks: assumes exactly those two sessions are distinguishable by name and trace-format; no event emission means it tests listing metadata only.
- Study note: useful reference for the Babeltrace live-session query API shape.

## `sources/lttng-tools/tests/regression/tools/live/test_lttng_ust_two_apps.py`
- Purpose: checks that a connected live viewer survives two consecutive traced applications and sees all events from both.
- Important flow: create live session, connect viewer first, run first app and wait for 10 messages, run second app and wait for 20 total, then destroy the session and verify graceful disconnect.
- Dependencies: relayd/sessiond, live viewer harness, optional dummy user for `PerUID`.
- Integration role: tests stream additions and inactive/active transitions while a viewer remains attached.
- Risks: polling loops have no hard timeout; assumes exact event counts and no duplicates.
- Study note: comments document an important subtlety: “inactive” from the viewer iterator does not mean globally quiescent.

## `sources/lttng-tools/tests/regression/tools/live/test_miss_short_lived_app.py`
- Purpose: verifies that a live viewer does not miss streams from a short-lived app when the session is destroyed immediately after app termination.
- Important flow: start live session/viewer, run one short-lived app, stop/destroy session right away, then assert the viewer still saw 10 messages.
- Dependencies: relayd/sessiond, optional dummy user for `PerUID`.
- Integration role: targets a race between live `GET_NEW_METADATA`/`GET_NEW_STREAMS` and session teardown.
- Risks: intentionally timing-dependent scenario; single `viewer.wait()` may be sensitive to harness behavior.
- Study note: docstring explicitly says this bug tends to reproduce intermittently when broken.

## `sources/lttng-tools/tests/regression/tools/live/test_new_viewer_does_not_see_old_events.py`
- Purpose: checks visibility semantics for a viewer attached after some events were already produced, using both `bt2` bindings and `babeltrace2` CLI.
- Important symbols: `test_with_babeltrace_bindings()`, `test_with_babeltrace_bin()`, per-PID accounting through added `VpidContextType`, and the `configurations` matrix varying viewer delay vs live timer.
- Dependencies: relayd/sessiond, `bt2`, `babeltrace2`, sockets, regex parsing, temp files, and the harness live viewer.
- Integration role: verifies live timer behavior determines whether pre-attach events are visible to new viewers.
- Risks: several timing loops are open-ended; the CLI path shells out repeatedly to detect connected clients; this file reaches into viewer internals (`viewer._drain()`).
- Study note: this is the clearest executable explanation of “old events” semantics in the live path.

## `sources/lttng-tools/tests/regression/tools/live/test_per_application_leaks.py`
- Purpose: regression test for leaked `/dev/shm/shm-ust-consumer*` file descriptors in consumerd, especially when relayd dies before apps start.
- Important symbols: `get_consumerd_pid()`, `count_process_dev_shm_fds()`, `count_dev_shm_fds()`, and `test_fd_leak()`.
- Dependencies: `/proc/<pid>/fd`, `pgrep`, relayd/sessiond, and live UST sessions.
- Integration role: watches consumerd-side resource cleanup across session start, repeated application launches, relayd death, and session destroy.
- Risks: post-destroy wait loop is intentionally unbounded; relies on process-name matching and `/proc` symlink targets; `PerPID` case is skipped for steady-state leak checking because reclamation timing is nondeterministic.
- Study note: the baseline comparison is “post-start equals post-destroy”, not “zero FDs”.

## `sources/lttng-tools/tests/regression/tools/lttng-ctl/Makefile.am`
- Purpose: Automake fragment for regression tools related to `liblttng-ctl` and UST control protocol fuzzing.
- Important config: only builds when shared libraries and `liblttng-ust-ctl` are available; defines `liblttng-ust-ctl-fuzz.la` and installs two Python noinst scripts.
- Dependencies: `$(UST_CTL_CPPFLAGS)`, `$(UST_CTL_LIBS)`, `$(URCU_LIBS)`, and `$(FORCE_SHARED_LIB_OPTIONS)`.
- Integration role: makes the fuzzing preload library available for the robust-protocol test.
- Risks: entire feature silently disappears under `NO_SHARED` or missing UST control library, so test availability is build-configuration-sensitive.
- Study note: `FORCE_SHARED_LIB_OPTIONS` matters because the library is meant for `LD_PRELOAD`, not normal static linkage.

## `sources/lttng-tools/tests/regression/tools/lttng-ctl/liblttng-ust-ctl-fuzz.cpp`
- Purpose: preloadable wrapper library that fuzz-injects `lttng_ust_ctl_unknown_command()` before real UST control operations.
- Important symbols: macro metaprogramming (`MAP`, `MAP_CURRYING`, `DEFINE_WRAPPER`), `lazy_initialize()`, `call_wrapper()`, and the set of wrapped `lttng_ust_ctl_*` functions.
- Dependencies: `dlsym(RTLD_NEXT, ...)`, `<lttng/ust-ctl.h>`, exported LTTng UST SIGBUS state, and the unknown-command robustness path in the client.
- Integration role: turns every wrapped control call into an ABI/protocol resilience test without changing daemon code.
- Risks: assumes concurrent `dlsym()` calls return the same address; only wrappers listed at the bottom are fuzzed, so new UST control entry points need manual coverage; assertions make failures fatal.
- Study note: the library is more about systematic interposition than random fuzzing.

## `sources/lttng-tools/tests/regression/tools/lttng-ctl/test_liblttng-ctl_abi.py`
- Purpose: compares the built `liblttng-ctl.so` ABI against a stored XML reference.
- Important symbols: `test_abi_diff()`, `abidw_command`, `abidiff_command`, `abi_ref/{version}/{machine}/abi.xml`, and `lttng-ctl.suppr`.
- Dependencies: `abidw`, `abidiff`, `gcc` for machine triplet discovery, and the built shared library under `src/lib/lttng-ctl/.libs`.
- Integration role: guards public ABI stability of `liblttng-ctl`.
- Risks: path construction for `suppressions_path` mixes `Path` and string formatting in a slightly odd way; `abidiff.returncode` bitmask semantics are hard-coded; skips entirely if reference XML is absent.
- Study note: the symlink target name is used to infer the library version directory.

## `sources/lttng-tools/tests/regression/tools/lttng-ctl/test_robust_protocol.py`
- Purpose: end-to-end validation that the UST control protocol tolerates injected unknown commands while still producing a valid trace.
- Important symbols: `LTTNG_SESSIOND_ENV_VARS=LD_PRELOAD=...`, `test_simple()`, `session.rotate()`, and `lttngtest.validate_trace(...)`.
- Dependencies: the preload library from `.libs/liblttng-ust-ctl-fuzz.so`, `bt2`, sessiond, and the harness test application.
- Integration role: black-box consumer of `liblttng-ust-ctl-fuzz.cpp`.
- Risks: hard dependency on build artifact existence; broad `except Exception` converts any failure to a TAP fail but can hide fine-grained diagnostics; `session` is destroyed in `finally` even after creation failures.
- Study note: the test’s success criterion is combined: no daemon/client-side protocol failure and a readable final trace.

## `sources/lttng-tools/tests/regression/tools/metadata/utils.sh`
- Purpose: small shell helpers for metadata-oriented tests.
- Important symbols: `get_env_value_ctf2()` delegates to `extract_ctf_2_prop.py`; `iso8601_to_lttng_dir_datetime()` rewrites `YYYY-MM-DDTHH:MM...` into the directory timestamp style.
- Dependencies: `$TESTDIR/utils/extract_ctf_2_prop.py` and Bash parameter expansion.
- Integration role: utility layer used by metadata/rotation tests.
- Risks: timezone trimming assumes a fixed trailing `-HHMM`-like suffix length; function name/comment say “tomorrow” nowhere here, just formatting.
- Study note: these helpers are narrow and format-specific.

## `sources/lttng-tools/tests/regression/tools/notification/base_client.c`
- Purpose: notification API test client focused on buffer-usage triggers and delivery semantics.
- Important symbols: global parsed state (`session_name`, `channel_name`, thresholds, `use_action_list`, `buffer_usage_type`, `domain_type`), `parse_arguments()`, main loop over `lttng_notification_channel_get_next_notification()`, and `handle_condition()`.
- Dependencies: public trigger/condition/action/notification APIs in `liblttng-ctl`.
- Integration role: external process used by notification regression scripts to subscribe, print sync/status lines, and validate received notifications.
- Risks: parsing uses positional arguments only; output strings are part of synchronization ABI; trigger cleanup/unsubscribe runs even after partial setup and assumes APIs tolerate nulls.
- Study note: supports both direct `notify` action and a `notify` inside an action list.

## `sources/lttng-tools/tests/regression/tools/notification/consumer_testpoints.cpp`
- Purpose: preloadable consumerd testpoints that expose a named FIFO to pause/resume data consumption.
- Important symbols: `__testpoint_consumerd_thread_data()`, `__testpoint_consumerd_thread_data_poll()`, `pause_pipe_path`, and dynamically resolved `data_consumption_paused` / `lttng_consumer_get_type`.
- Dependencies: consumer-only symbols found via `dlsym(nullptr, ...)`, `lttng_pipe_named_open()`, and `CONSUMER_PAUSE_PIPE_PATH`.
- Integration role: fault-injection/control channel used by notification tests that need to manipulate buffer fill level deterministically.
- Risks: relies on symbol names in daemon binaries; only freshest FIFO byte wins because reads purge the pipe; destructor unlinks the FIFO unconditionally.
- Study note: domain suffix selection (`kernel`, `ust32`, `ust64`) is encoded here.

## `sources/lttng-tools/tests/regression/tools/notification/notification.cpp`
- Purpose: large TAP-based regression suite for notification triggers, subscriptions, filters, exclusions, capture descriptors, kprobes/uprobes/syscalls, and buffer-usage behavior.
- Important symbols: field validators (`validate_*`), capture descriptors (`generate_capture_descr`, `generate_blob_capture_descr`), trigger builders (`create_tracepoint_event_rule_trigger`, `register_buffer_usage_notify_trigger`), notification readers, and scenario dispatch in `main()`.
- Dependencies: broad `liblttng-ctl` trigger/condition/evaluation APIs, test applications, named-pipe testpoints, TAP, and optional kernel instrumentation.
- Integration role: central executable testbed for notification subsystem semantics and captured-field ABI.
- Risks: very stateful globals (`app_pid`, `app_state_file`, pipe arg indices); expected payload values are tightly coupled to `gen-ust-events`/kernel test generators; many tests are timing-sensitive due to asynchronous notification delivery.
- Study note: `test_capture_base_fields` and `test_capture_blob_fields` are the best compact map of what capture/evaluation types the suite expects.

## `sources/lttng-tools/tests/regression/tools/notification/rotation.c`
- Purpose: tests notification delivery for session rotation ongoing/completed conditions and their evaluations.
- Important symbols: `setup_rotation_trigger()`, `test_notification()`, `test_rotation_ongoing_notification()`, `test_rotation_completed_notification()`, and `struct session`.
- Dependencies: rotation-related condition/evaluation APIs, notification channel, and `lttng_rotate_session()`.
- Integration role: validates that rotation triggers can be registered/subscribed and that completed notifications carry a local archive location matching the session output path.
- Risks: `expected_rotation_id` is declared but unused; polling uses `sleep(1)` while waiting for completion; assumes local archive location type.
- Study note: this file checks both condition metadata and evaluation payload, not just notification presence.

## `sources/lttng-tools/tests/regression/tools/notification/sessiond_testpoints.cpp`
- Purpose: preloadable sessiond-side testpoints that pause/resume notifier event consumption through a FIFO.
- Important symbols: `__testpoint_sessiond_thread_notification()`, `__testpoint_sessiond_handle_notifier_event_pipe()`, `NOTIFIER_PAUSE_PIPE_PATH`, and dynamically resolved `notifier_consumption_paused`.
- Dependencies: `lttng_pipe_named_open()`, preload injection, sessiond internal symbol names.
- Integration role: companion to `consumer_testpoints.cpp` for tests that need to back up the notification pipeline itself.
- Risks: line `static int *notifier_notif_consumption_state; ;` contains a stray extra semicolon only cosmetically; error handling after pipe reads treats any non-`EAGAIN` errno as failure.
- Study note: unlike the consumer version, there is no domain suffixing because sessiond has one notifier path.

## `sources/lttng-tools/tests/regression/tools/notification/util_event_generator.py`
- Purpose: generic signal-controlled event generator process for notification tests across kernel tracepoints, syscalls, userspace probes, and UST apps.
- Important symbols: `event_generator()`, signal handlers `SIGUSR1`/`SIGUSR2`, generator backends (`generate_filter_events`, `generate_syscalls`, `generate_userspace_probe_testapp`, `generate_userspace_testapp`), and env-overridable binary paths.
- Dependencies: `taskset`, `/proc/lttng-test-filter-event`, test binaries under `utils/testapp`, and `lttngtest.online_cpus()`.
- Integration role: long-lived helper process that can be suspended/resumed by tests to control when notifications fire.
- Risks: default arguments use mutable lists; `generate_syscalls()` prints args and references `p.returncode` in an error path where `p` is undefined; state-machine naming (`run`) is not obvious on first read.
- Study note: for userspace-probe ELF tests, it intentionally bypasses the libtool wrapper to keep the instrumented inode stable.

## `sources/lttng-tools/tests/regression/tools/regen-metadata/test_regenerate_rotate.py`
- Purpose: validates that rapid metadata regeneration plus session rotation does not corrupt archived metadata/traces.
- Important symbols: `test_regenerate_rotate_local_ust()`, `test_regenerate_rotate_local_kernel()`, `validate_paths()`, destructive-storage `setup()/teardown()`, and `check_requirements()`.
- Dependencies: sessiond, optional kernel tracer, many external tools (`truncate`, `losetup`, `mkfs.ext4`, `dmsetup`, `mount`, `umount`, `blockdev`), and `lttngtest.count_events()`.
- Integration role: reproduces race conditions by writing traces onto a delayed block device and validating rotated archives in batches.
- Risks: substantial system-side effects, root-only, destructive-test gated; storage setup is complex and failure-prone; `validate_paths()` deletes chunks after validation, so postmortem data depends on preservation logic.
- Study note: delaying writes is the core trick to widening the regenerate/rotate race window.

## `sources/lttng-tools/tests/regression/tools/rotation/rotate_utils.sh`
- Purpose: shared shell helpers for rotation tests, including path cleanup, archive-name pattern validation, timer-rotation checks, and archive-count waiting.
- Important symbols: `clean_path()`, `get_chunk_pattern()`, `validate_test_chunks()`, `rotate_timer_test()`, and `trace_until_n_archives()`.
- Dependencies: Bash `extglob`, GNU `date -d`, external validation helpers like `validate_trace_count`/`validate_trace_empty`, and environment variables such as `$SESSION_NAME` and `$EVENT_NAME`.
- Integration role: abstracts common assertions about archive directory naming and per-chunk event distribution.
- Risks: spelling variable `tommorow` is harmless but sloppy; many expansions are unquoted; date logic is local-time dependent and only accounts for today/tomorrow rollover.
- Study note: `get_chunk_pattern()` effectively codifies the expected on-disk archive naming scheme.
