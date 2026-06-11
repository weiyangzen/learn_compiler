## `sources/lttng-tools/tests/regression/tools/rotation/schedule_api.c`
- Purpose: TAP C test for the session rotation schedule control API, covering argument validation, uninitialized schedules, getters, and add/list/remove flows for size-threshold and periodic schedules.
- Important symbols: `schedules_equal()` compares schedule type plus either threshold or period; `SIZE_THRESHOLD_BYTES` and `PERIODIC_TIME_US` provide canonical test values; `session_name` is injected from `argv[1]`.
- Dependencies/integration: uses `lttng/lttng.h` rotation APIs plus `tap/tap.h`; assumes an existing session name passed by the harness and validates list results via `lttng_session_list_rotation_schedules()`.
- Risks/study notes: tests only single-schedule happy paths and invalid inputs, not duplicate schedules or mixed schedule lists; `schedules_equal()` hard-fails on unknown schedule types, so new schedule kinds would require test updates.

## `sources/lttng-tools/tests/regression/tools/save-load/test_save_load.py`
- Purpose: Python regression suite for session save/load persistence across UST, kernel, and agent domains, including rules, filters, wildcard exclusions, trackers, log levels, kprobes/functions, and syscall handling.
- Important symbols: `_find_session_by_name()` and `_find_recording_rule()` are generic helpers; each `test_*` follows create -> configure -> `save_sessions()` -> destroy -> `load_sessions()` -> revalidate; `run_test()` centralizes TAP reporting and exception capture.
- Dependencies/integration: depends heavily on in-tree `lttngtest` and `lttngtest.lttngctl` abstractions, `TracingDomain` enums, typed event-rule classes, and test-environment features like `kernel_module()`, dummy user/group creation, and destructive-test gating.
- Risks/study notes: equality semantics of rule objects are crucial, especially for reconstructed filters/log levels; syscall verification intentionally matches substrings because save/load may rewrite names with entry/exit suffixes; kernel and destructive coverage is runtime-gated, so some paths may be underexercised in normal CI.

## `sources/lttng-tools/tests/regression/tools/sparse-buffer/test_sparse_buffer.py`
- Purpose: broad regression suite for sparse-buffer behavior, preallocation policy, reclaim policies, save/load persistence, explicit reclaim commands, and snapshot/rotation interactions.
- Important symbols: `wait_for_memory_reclaim_timer()` is the key synchronization primitive, attaching `gdb` to `ustconsumerd` and breaking on `lttng::consumer::memory_reclaim_timer_task::_run`; multiple XML-parsing helpers extract MI attributes like `preallocation_policy`, `reclaim_policy`, memory usage, and stream count.
- Dependencies/integration: requires `lttngtest`, raw MI XML from `list_session_raw()`, system tools (`pgrep`, `gdb`, `getconf`), and internal test-environment state like `test_env._sessiond.pid`; test variants span discard/overwrite, per-CPU/per-channel, and snapshot/non-snapshot.
- Risks/study notes: this file is timing-sensitive and platform-sensitive; many assertions depend on consumer timing, page size, and precise reclamation sequencing. It also relies on internal `lttngtest` methods/fields (`_mi_get_in_element`, `_Environment`, `_sessiond`), so helper refactors could break tests without LTTng behavior changes.

## `sources/lttng-tools/tests/regression/tools/trace-format/test_empty_event_field_name.py`
- Purpose: validates that a UST event containing an empty field identifier is traceable in both CTF 1.8 and CTF 2.
- Important symbols: `test_event_empty_identifier()` creates a session with configurable `trace_format`, enables `tp:tptest_empty`, regenerates metadata explicitly with `SessionRegenerateTarget.Metadata`, rotates, then counts events.
- Dependencies/integration: uses `lttngtest`, `bt2` is imported but not directly used here, and depends on the test application launched with `emit_event_with_empty_field_name=True`.
- Risks/study notes: the assertion is minimal: only event/discard counts are checked, not field decoding semantics. Metadata regeneration is part of the scenario, so this test also indirectly covers metadata rewrite behavior.

## `sources/lttng-tools/tests/regression/tools/trace-format/test_sessiond_default_trace_format.py`
- Purpose: verifies session daemon default trace-format selection via CLI option and environment variable, plus explicit session-level override precedence.
- Important symbols: `_is_ctf2_trace()` inspects the metadata preamble version via `extract_prop()`; `_capture_trace()` is a reusable local UST capture helper; the four `_test_*` functions each open their own test environment with different `sessiond` settings.
- Dependencies/integration: uses `bt2`, `extract_ctf_2_prop.extract_prop`, and `trace_format_helpers.get_metadata_directory`; `sessiond_extra_args` and `extra_env_vars` are passed through `lttngtest.test_environment()`.
- Risks/study notes: detection is metadata-format-based, not event-content-based. The file depends on Babeltrace >= 2.1 and on JSON parseability of extracted CTF 2 metadata; malformed metadata falls back to “not CTF 2”.

## `sources/lttng-tools/tests/regression/tools/trace-format/test_trace_format_kernel.py`
- Purpose: kernel-domain trace-format parity test that captures a local kernel trace and delegates cross-format comparison to shared helpers.
- Important symbols: `capture_local_kernel_trace()` builds a session, tracks the current PID via `kernel_vpid_process_attribute_tracker`, enables `lttng_test_filter_event`, writes to `/proc/lttng-test-filter-event`, then stops and destroys the session.
- Dependencies/integration: depends on `lttngtest.kernel_module("lttng-test")`, `trace_format_helpers.test_local_trace_all_formats()`, Babeltrace, and kernel-test enablement from `lttngtest._Environment.run_kernel_tests()`.
- Risks/study notes: the PID tracker + procfs write path assumes the helper module emits events attributable to the current process; pretty-output expectations are architecture-specific via `.32` suffix selection.

## `sources/lttng-tools/tests/regression/tools/trace-format/test_trace_format_ust.py`
- Purpose: UST-domain trace-format parity test for local traces plus extra snapshot coverage for both CTF 2 and CTF 1.8.
- Important symbols: `capture_local_ust_trace()` records `tp:tptest` from a launched test app; `test_snapshot_traces()` creates parallel snapshot sessions, validates metadata first-byte differences (`0x1e` for CTF 2), and counts decoded events.
- Dependencies/integration: leans on `trace_format_helpers` for format-comparison and event-count checks; uses `lttngtest.TraceFormat`, snapshot APIs, and `bt2`.
- Risks/study notes: snapshot validation checks trace readability and metadata framing, but not deeper semantic equivalence beyond event counts. It assumes both sessions can trace the same app concurrently without interference.

## `sources/lttng-tools/tests/regression/tools/trace-format/trace_format_helpers.py`
- Purpose: shared utilities for trace-format tests: metadata discovery, CTF 2 metadata smoke checks, Babeltrace text conversions, output canonicalization, event counting, and full cross-format comparison orchestration.
- Important symbols: `compare_text_files()` provides line-by-line diagnostics; `get_metadata_directory()` finds the first `metadata` file in a trace tree; `censor_section*()` removes host/format-specific noise; `test_local_trace_all_formats()` is the top-level harness.
- Dependencies/integration: uses `bt2` plugins and `QueryExecutor`, `babeltrace2` CLI sinks (`sink.text.pretty`, `sink.text.details`), regex-based output normalization, and `lttngtest` TAP cases.
- Risks/study notes: text comparisons depend on aggressive censoring to absorb machine differences, so studying `censor_section_lines()` is key to understanding what trace differences are considered acceptable. `check_trace_event_counts()` uses private `bt2._EventMessageConst`, which is stable enough in tests but not public API style.

## `sources/lttng-tools/tests/regression/tools/trigger/hidden/hidden_trigger.cpp`
- Purpose: verifies that implicit triggers created for size-based rotation schedules are hidden from `liblttng-ctl` trigger listings.
- Important symbols: `get_registered_triggers_count()` wraps `lttng_list_triggers()`; `setup_session_with_size_rotation_schedule()` creates a local UST session, enables a channel, starts tracing, adds a size-threshold rotation schedule, and leaves it active for inspection.
- Dependencies/integration: uses low-level C API objects like `lttng_session_descriptor`, `lttng_handle`, `lttng_channel`, and rotation schedule APIs; TAP is used for a single assertion.
- Risks/study notes: the session deliberately has no event rules, so consumed size should stay flat; the test is about visibility, not schedule firing. It assumes a clean daemon state and bails if triggers already exist.

## `sources/lttng-tools/tests/regression/tools/trigger/name/trigger_name.cpp`
- Purpose: exercises trigger naming semantics: anonymous, explicit-name, automatic-name, duplicate registration, and unregistration using either original or listed trigger instances.
- Important symbols: `create_trigger()` builds a generic notify trigger on session-consumed-size; `unregister_all_triggers()` and `get_registered_triggers_count()` provide cleanup/state assertions; the test matrix is driven by `test_functions[]` over both unregistration modes.
- Dependencies/integration: built on `lttng_trigger`, `lttng_condition_session_consumed_size_*`, `lttng_action_notify_create()`, and trigger list APIs; `common/macros.hpp` provides `ARRAY_SIZE` and assertions.
- Risks/study notes: there is a likely test bug in `double_register_automatic_name_trigger()`: the second registration stores into `ret` but the `ok()` checks `ret_code`, so that assertion may not validate the intended call result. The file also assumes no pre-existing triggers and uses daemon-global state.

## `sources/lttng-tools/tests/regression/tools/trigger/utils/notification-client.cpp`
- Purpose: standalone notification consumer used by trigger tests to subscribe to notify-capable triggers and wait for either a fixed count or an end-trigger notification.
- Important symbols: command-line options include `--trigger`, `--count`, `--end-trigger`, and `--sync-after-notif-register`; `action_list_contains_notify()` inspects list actions; `is_trigger_name()` validates notification origin.
- Dependencies/integration: uses notification channel APIs, trigger listing/subscription APIs, and a `create_file()` helper from local `utils.h` for synchronization with other test processes.
- Risks/study notes: it only supports named triggers and requires matching trigger names to subscribe. Subscription logic skips triggers whose top-level action is not notify or a notify-containing list, so composite action coverage is intentionally narrow.

## `sources/lttng-tools/tests/regression/tools/trigger/utils/register-some-triggers.cpp`
- Purpose: test utility that registers a small catalog of named triggers covering session-consumed-size, buffer-usage high/low by bytes/ratio, and session-rotation ongoing/completed conditions.
- Important symbols: `register_trigger()` centralizes create/register/destroy flow; helper families `create_*_condition()` and `fill_*_condition()` construct condition variants; `tests[]` maps command names to registration routines.
- Dependencies/integration: uses a wide slice of condition APIs and always wraps them in an action list containing a single notify action, making these triggers compatible with notification-client tests.
- Risks/study notes: all registrations are hard-asserted with `LTTNG_ASSERT`, so failures abort instead of reporting gracefully. Names are fixed strings, so repeated runs against a dirty daemon can collide.

## `sources/lttng-tools/tests/regression/ust/Makefile.am`
- Purpose: top-level Automake manifest for UST regression tests, defining which subdirectories build under `HAVE_LIBLTTNG_UST_CTL`.
- Important symbols/configuration: `SUBDIRS` is feature-gated, with `baddr-statedump` and `ust-dl` added only when `HAVE_OBJCOPY`; `EXTRA_DIST` copies a few standalone scripts into out-of-tree build directories via `all-local`.
- Dependencies/integration: ties many regression suites into the build; `clean-local` mirrors the copy behavior to keep build trees clean.
- Risks/study notes: feature guards mean test coverage varies with configure-time dependencies. The explicit copy pattern is repeated throughout the tree and is important for out-of-tree builds.

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/Makefile.am`
- Purpose: builds the `prog` test binary and produces stripped/debug-linked variants to exercise build-id and debug-link statedump events.
- Important symbols/configuration: `prog.debug` uses `objcopy --only-keep-debug`; `prog.strip` copies `prog`, strips debug info, and adds a GNU debuglink; `CLEANFILES` removes generated binaries.
- Dependencies/integration: requires `OBJCOPY`, `UST_LIBS`, and `DL_LIBS`; copies the Python test and README for out-of-tree execution.
- Risks/study notes: this is binary-tooling-heavy: correct `objcopy` behavior is part of the test input, not just build plumbing. If toolchain debuglink behavior changes, the runtime test may fail even if tracing is correct.

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/prog.c`
- Purpose: minimal UST-linked executable used as a statedump target.
- Important symbols: defines `TRACEPOINT_DEFINE` and includes `tp.h`, but `main()` only sleeps and exits.
- Dependencies/integration: built together with `tp.c`/`tp.h`; the existence of the provider and the binary’s debug/build-id sections matter more than emitted user events.
- Risks/study notes: no tracepoints are emitted; the test is about process/binary statedump metadata generated when the app is traced.

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/test_baddr-statedump.py`
- Purpose: confirms that tracing the stripped/debug-linked test program produces key UST statedump events for binary info, build ID, and debug link.
- Important symbols: expected events are `lttng_ust_statedump:*`; the test starts a user session with wildcard rule `"*"`, runs `prog.strip`, then iterates the trace with `bt2`.
- Dependencies/integration: depends on the build products from the local `Makefile.am`, `lttngtest` environment management, and Babeltrace event iteration.
- Risks/study notes: it checks only presence (`count > 0`), not payload correctness. This makes it a broad smoke test for statedump coverage rather than a metadata-content verifier.

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/tp.c`
- Purpose: probe-definition translation unit for the local provider.
- Important symbols: `TRACEPOINT_CREATE_PROBES` plus `#include "tp.h"` causes probe code emission.
- Dependencies/integration: paired with `prog.c` and `tp.h`; required for the executable to contain provider metadata.
- Risks/study notes: standard LTTng-UST provider pattern; no standalone logic.

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/tp.h`
- Purpose: declares the `my_provider:my_first_tracepoint` UST tracepoint used to instantiate provider metadata in the test binary.
- Important symbols: provider macros `TRACEPOINT_PROVIDER`, `TRACEPOINT_INCLUDE`, and one `TRACEPOINT_EVENT` with integer and string fields.
- Dependencies/integration: consumed by both `prog.c` and `tp.c`, then expanded by `<lttng/tracepoint-event.h>`.
- Risks/study notes: the event is not actually emitted by `prog.c`; its presence mainly ensures realistic tracepoint-provider sections in the binary.

## `sources/lttng-tools/tests/regression/ust/before-after/Makefile.am`
- Purpose: packages the `test_before_after` script for execution.
- Important symbols/configuration: `noinst_SCRIPTS`, `EXTRA_DIST`, and the usual out-of-tree copy/cleanup hooks.
- Dependencies/integration: integrates a script-only test directory into Automake.
- Risks/study notes: no build logic beyond distribution/copy behavior.

## `sources/lttng-tools/tests/regression/ust/blob-type/Makefile.am`
- Purpose: packages `test_blob_type.py`.
- Important symbols/configuration: `noinst_SCRIPTS`, `EXTRA_DIST`, and copy/cleanup hooks for out-of-tree builds.
- Dependencies/integration: script-only test manifest.
- Risks/study notes: no compiled inputs are declared here, so the Python test relies on external/in-tree test applications.

## `sources/lttng-tools/tests/regression/ust/blob-type/test_blob_type.py`
- Purpose: validates UST blob field support and media-type annotations in both CTF 1.8 and CTF 2.
- Important symbols: `expected_events` describes per-event field names and expected payload representation differences between `ctf1` and `ctf2`; `validate_trace()` counts events and matches field contents; `validate_metadata()` regex-matches metadata comments/JSON.
- Dependencies/integration: uses `bt2` trace iteration and metadata queries, the in-tree `gen-ust-events` application, and `lttngtest` session handling with explicit `trace_format`.
- Risks/study notes: it compares stringified field values, which is pragmatic but somewhat representation-sensitive. The metadata checks are deliberately format-specific: comments in CTF 1.8 versus JSON `media-type` properties in CTF 2.

## `sources/lttng-tools/tests/regression/ust/blocking/Makefile.am`
- Purpose: packages the `test_blocking` script.
- Important symbols/configuration: standard `noinst_SCRIPTS`/`EXTRA_DIST` and copy cleanup.
- Dependencies/integration: script-only Automake entry.
- Risks/study notes: no visible code beyond packaging.

## `sources/lttng-tools/tests/regression/ust/buffers-pid/Makefile.am`
- Purpose: packages the `test_buffers_pid` script.
- Important symbols/configuration: standard script distribution and out-of-tree copy hooks.
- Dependencies/integration: script-only Automake entry.
- Risks/study notes: no visible runtime logic in this manifest.

## `sources/lttng-tools/tests/regression/ust/clock-override/Makefile.am`
- Purpose: conditionally builds a shared clock-override plugin and packages `test_clock_override`.
- Important symbols/configuration: `NO_SHARED` disables plugin build entirely; otherwise `lttng-ust-clock-override-test.la` is built as a shared module with explicit `rpath`; `CLEANFILES` covers the generated `.so` variants in the no-shared branch.
- Dependencies/integration: integrates an override plugin into UST tests; shared-library support is a hard prerequisite for the runtime scenario.
- Risks/study notes: build behavior diverges sharply on `NO_SHARED`. The comment notes libtool/rpath constraints, which are part of making the override discoverable at runtime.

## `sources/lttng-tools/tests/regression/ust/clock-override/lttng-ust-clock-override-test.c`
- Purpose: implements a UST trace clock override plugin used by regression tests.
- Important symbols: `plugin_read64()` freezes time at zero, `plugin_freq()` returns 1 KHz, `plugin_uuid()/name()/description()` provide required clock metadata, and `lttng_ust_clock_plugin_init()` registers all callbacks then enables override.
- Dependencies/integration: depends on `<lttng/ust-clock.h>` callback registration APIs and exports `lttng_ust_clock_plugin_init` for plugin loading.
- Risks/study notes: failures are fatal via `exit(EXIT_FAILURE)`, which is appropriate for a plugin test fixture. The frozen clock makes traces deterministic but unrealistic, so the plugin is strictly for validation scenarios.

## `sources/lttng-tools/tests/regression/ust/daemon/Makefile.am`
- Purpose: builds a UST test program that calls `daemon()` and packages the matching Python test.
- Important symbols/configuration: `daemon` links with `-llttng-ust-fork`, indicating the test depends on UST fork/daemon handling; warnings are relaxed for tracepoint headers.
- Dependencies/integration: compiled from `daemon.c` and `ust_tests_daemon.h`, with out-of-tree test script copying.
- Risks/study notes: linking `lttng-ust-fork` is the notable ABI/runtime dependency; without it, post-daemon behavior could differ.

## `sources/lttng-tools/tests/regression/ust/daemon/daemon.c`
- Purpose: emits tracepoints before and after a `daemon(0, 1)` call to validate daemonization behavior under UST.
- Important symbols: `before_daemon`, `after_daemon_child`, and `after_daemon_parent` tracepoints; stdout prints `parent_pid` and `child_pid` for the Python test to correlate events by PID.
- Dependencies/integration: uses provider definitions from `ust_tests_daemon.h` and relies on `daemon()` semantics plus `lttng-ust-fork` integration.
- Risks/study notes: success path traces only in the child after daemonization; parent-side failure path emits `after_daemon_parent` and exits with error.

## `sources/lttng-tools/tests/regression/ust/daemon/test_daemon.py`
- Purpose: verifies that pre-daemon and post-daemon-child tracepoints are attributed to the expected parent and child PIDs.
- Important symbols: reads `parent_pid`/`child_pid` from subprocess stdout, then partitions decoded events by `pid` payload field and checks exact presence/absence expectations.
- Dependencies/integration: depends on `daemon` binary stdout format, `bt2` event iteration, and `lttngtest` environment/session helpers.
- Risks/study notes: it relies on the event payload containing `"pid"` and on direct access to `daemon_process._process.stdout`, which is a private-ish wrapper detail.

## `sources/lttng-tools/tests/regression/ust/daemon/ust_tests_daemon.h`
- Purpose: declares tracepoints used around the `daemon()` transition.
- Important symbols: provider `ust_tests_daemon` with events `before_daemon`, `after_daemon_child`, and `after_daemon_parent`; first two carry `pid_t pid`.
- Dependencies/integration: included by `daemon.c` and expanded via `<lttng/tracepoint-event.h>`.
- Risks/study notes: the parent failure event has no fields, so the test intentionally ignores it and focuses on the two PID-bearing events.

## `sources/lttng-tools/tests/regression/ust/exit-fast/Makefile.am`
- Purpose: builds the fast-exit test program and packages the Python validator.
- Important symbols/configuration: `exit-fast` links against `UST_LIBS`; warnings are relaxed for tracepoint headers.
- Dependencies/integration: standard small C fixture + Python test arrangement.
- Risks/study notes: nothing unusual beyond the runtime scenario being crash/kill-sensitive.

## `sources/lttng-tools/tests/regression/ust/exit-fast/exit-fast.c`
- Purpose: emits one tracepoint, then either exits normally or kills itself with `SIGKILL`, testing flush/survivability of last events.
- Important symbols: `"suicide"` CLI argument selects the `SIGKILL` path; both branches emit `ust_tests_exitfast:message` with distinct strings.
- Dependencies/integration: uses `ust_tests_exitfast.h` provider and standard signal APIs.
- Risks/study notes: this is intentionally a stress case for event durability around abrupt process termination.

## `sources/lttng-tools/tests/regression/ust/exit-fast/test_exit-fast.py`
- Purpose: checks that one normal-exit event and one SIGKILL-path event are both captured.
- Important symbols: launches the app twice, collects all event messages, and validates count plus payload strings in order.
- Dependencies/integration: depends on `exit-fast` binary, `bt2` iteration, and `lttngtest` wrapper APIs.
- Risks/study notes: the second invocation expects a non-zero exit and swallows that error. The final diagnostic string mistakenly formats the second expected message with `normal_exit_message`, but the assertion itself compares against `suicide_exit_message`.

## `sources/lttng-tools/tests/regression/ust/exit-fast/ust_tests_exitfast.h`
- Purpose: declares a single tracepoint carrying a message string for the fast-exit test.
- Important symbols: provider `ust_tests_exitfast`, event `message`, and `TRACEPOINT_LOGLEVEL(..., TRACE_INFO)`.
- Dependencies/integration: included by `exit-fast.c`; payload is a single `ctf_string(message, text)`.
- Risks/study notes: the loglevel annotation means this header also participates in log-level-related UST metadata behavior.

## `sources/lttng-tools/tests/regression/ust/fork/Makefile.am`
- Purpose: builds two executables used to test tracing across `fork()` and `execve()`, and packages the Python validator.
- Important symbols/configuration: both binaries link `-llttng-ust-fork`; `fork` includes the shared tracepoint header, while `fork2` is a second executable entered via `execve`.
- Dependencies/integration: uses `ust_tests_fork.h` for shared provider definitions.
- Risks/study notes: the test setup is specifically about lifecycle transitions, so the `lttng-ust-fork` linkage is central.

## `sources/lttng-tools/tests/regression/ust/fork/fork.c`
- Purpose: parent/child driver that emits events before fork, after fork in each branch, and `execve()`s `fork2` in the child.
- Important symbols: stdout emits `parent_pid` and `child_pid`; tracepoints are `before_fork`, `after_fork_child`, and `after_fork_parent`.
- Dependencies/integration: child calls `execve(argv[1], ...)`, so the Python test passes the `fork2` path explicitly; provider comes from `ust_tests_fork.h`.
- Risks/study notes: correctness depends on the environment being propagated through `execve()` so the new image remains traceable.

## `sources/lttng-tools/tests/regression/ust/fork/fork2.c`
- Purpose: post-`execve()` child executable that emits `after_exec`.
- Important symbols: prints `"IN FORK2"` and emits `ust_tests_fork:after_exec` with its PID.
- Dependencies/integration: shares the same provider header as `fork.c`, enabling a contiguous logical event sequence across exec.
- Risks/study notes: intentionally tiny; its main role is proving the provider still works in the exec’d image.

## `sources/lttng-tools/tests/regression/ust/fork/test_fork.py`
- Purpose: validates event attribution across parent and child around fork/exec.
- Important symbols: parses `parent_pid` and `child_pid` from stdout, then counts expected events per PID using each event payload’s `pid`.
- Dependencies/integration: depends on both executables’ stdout formats and on decoded payloads exposing `pid`.
- Risks/study notes: like the daemon test, it uses `fork_process._process.stdout`, which couples it to `lttngtest` internals.

## `sources/lttng-tools/tests/regression/ust/fork/ust_tests_fork.h`
- Purpose: shared provider definition for the fork/exec lifecycle tests.
- Important symbols: provider `ust_tests_fork` with four PID-carrying events: `before_fork`, `after_fork_child`, `after_fork_parent`, `after_exec`.
- Dependencies/integration: included by both executables so the same event schema spans both images.
- Risks/study notes: simple header, but important for ABI consistency across the exec boundary.

## `sources/lttng-tools/tests/regression/ust/getcpu-override/Makefile.am`
- Purpose: conditionally builds a shared getcpu-override plugin and packages `test_getcpu_override`.
- Important symbols/configuration: plugin build is skipped when `NO_SHARED`; `.la` is forced shared with explicit `rpath`, mirroring the clock-override pattern.
- Dependencies/integration: shared-library support and runtime plugin discovery are required for the test scenario.
- Risks/study notes: another case where build-system behavior is part of the test input.

## `sources/lttng-tools/tests/regression/ust/getcpu-override/lttng-ust-getcpu-override-test.c`
- Purpose: provides a deterministic `getcpu` override plugin for UST.
- Important symbols: `plugin_getcpu()` returns a repeating pseudo-random CPU sequence derived from a 256-entry static table modulo `_SC_NPROCESSORS_CONF`; `lttng_ust_getcpu_plugin_init()` registers it via `lttng_ust_getcpu_override()`.
- Dependencies/integration: depends on `<lttng/ust-getcpu.h>` and exports a well-known plugin init symbol.
- Risks/study notes: comments make clear this is probabilistic validation, not proof of perfect correctness. CPU IDs vary with configured processor count, so tests must reconstruct the same modulo behavior.

## `sources/lttng-tools/tests/regression/ust/high-throughput/Makefile.am`
- Purpose: builds a high-event-rate generator and packages both normal and snapshot throughput tests.
- Important symbols/configuration: `gen-events` is built from `main.c`, `tp.c`, `tp.h`; two Python scripts are distributed.
- Dependencies/integration: standard UST test program plus script pairing.
- Risks/study notes: no special build logic, but this directory’s runtime tests are intentionally expensive.

## `sources/lttng-tools/tests/regression/ust/high-throughput/main.c`
- Purpose: emits one million `tp:tptest` events, optionally after a delay, to stress throughput and loss accounting.
- Important symbols: initializes a `SIGUSR1` handler with `SA_RESTART`; payload includes integers, network-order integers, arrays, sequences, strings, and floats/doubles.
- Dependencies/integration: provider defined in local `tp.h`; the event schema matches what later format/linking tests validate.
- Risks/study notes: the signal handler suggests interaction with external control during tracing. The loop is intentionally large and single-threaded.

## `sources/lttng-tools/tests/regression/ust/high-throughput/test_high_throughput.py`
- Purpose: checks that under heavy load, `received + discarded == expected` across multiple concurrent traced applications.
- Important symbols: default `app_count` is `2 * online_cpus()`, `events_per_app` is 1,000,000, and `parallel_count_events()` is used for scalable counting.
- Dependencies/integration: requires long-regression mode, `WaitTraceTestApplicationGroup`, and UST event `tp:tptest`.
- Risks/study notes: this is a conservation-of-events test, not a zero-loss test. It is gated out unless long regressions are enabled.

## `sources/lttng-tools/tests/regression/ust/high-throughput/test_high_throughput_snapshot.py`
- Purpose: validates snapshot-mode discarded-event accounting, especially that the terminal packet carries the same `events_discarded` value as the last regular packet.
- Important symbols: runs one normal app and one app that emits oversized events, snapshots twice, compares discarded counts, then reads packet headers directly from the per-CPU channel file using fixed x86_64 CTF1 offsets.
- Dependencies/integration: uses `bt2`, `taskset`, direct file I/O into trace stream files, and page size from `getconf PAGE_SIZE`.
- Risks/study notes: this is architecture- and layout-sensitive by design: it only runs on 64-bit x86_64 and hardcodes offset `72`. It is more of an ABI/layout regression than a generic functional test.

## `sources/lttng-tools/tests/regression/ust/high-throughput/tp.c`
- Purpose: probe-definition unit for the high-throughput provider.
- Important symbols: `TRACEPOINT_CREATE_PROBES` with `tp.h`.
- Dependencies/integration: paired with `main.c`/`tp.h`.
- Risks/study notes: standard generated-probe stub.

## `sources/lttng-tools/tests/regression/ust/high-throughput/tp.h`
- Purpose: declares the rich `tp:tptest` event schema used in throughput and format tests.
- Important symbols: event fields cover integers, network-order integers, arrays, text arrays, binary/text sequences, string, float, and double payloads.
- Dependencies/integration: reused conceptually by other tests that validate UST event content and formatting.
- Risks/study notes: because it exercises many field encodings, it is a useful schema for cross-format and decoding regressions, not just throughput.

## `sources/lttng-tools/tests/regression/ust/java-jul/JTestLTTng.java`
- Purpose: small Java JUL application that emits logger events through the LTTng JUL agent.
- Important symbols: attaches `LttngLogHandler` to loggers `JTestLTTng` and `JTestLTTng2`; optional CLI args enable `finest` and second-logger events; handler is explicitly `close()`d.
- Dependencies/integration: depends on `org.lttng.ust.agent.jul.LttngLogHandler` and JUL logger levels.
- Risks/study notes: explicit `close()` is important because agent shutdown/socket cleanup is part of the runtime contract the comments call out.

## `sources/lttng-tools/tests/regression/ust/java-jul/Makefile.am`
- Purpose: packages the JUL Java source and helper scripts, and conditionally compiles/distributes Java sources when the JUL agent is enabled.
- Important symbols/configuration: `TEST_JAVA_JUL_AGENT` gates `dist_noinst_JAVA`; `static_file` copies scripts into builddir; `clean-local` removes `.class` files.
- Dependencies/integration: combines shell-based and Java-based test assets.
- Risks/study notes: build/test behavior changes with Java-agent configure options.

## `sources/lttng-tools/tests/regression/ust/java-jul/test_ust_app_ctl_path_separators.sh`
- Purpose: shell regression test for colon-separated `LTTNG_UST_APP_PATH` and `LTTNG_UST_CTL_PATH` handling with the Java JUL agent and session daemon.
- Important symbols: uses helper functions from `utils.sh`, creates two temporary ctl dirs, starts `sessiond` with `LTTNG_SESSIOND_ENV_VARS`, runs the Java app with matching `LTTNG_UST_APP_PATH`, then validates 100 `lttng_jul:event` events.
- Dependencies/integration: depends on the shell helper framework, sessiond startup wrappers, Java runtime/classpath, and agent library resolution via `java.library.path`.
- Risks/study notes: path-separator handling is the core scenario; the test is Linux/Unix-specific and tightly coupled to the shell harness.

## `sources/lttng-tools/tests/regression/ust/java-log4j/JTestLTTngLog4j.java`
- Purpose: Log4j 1.x test app that emits logger events through the LTTng Log4j agent.
- Important symbols: creates two loggers, forces both to `Level.ALL` to avoid inherited filtering, configures console logging via `BasicConfigurator`, and attaches `LttngLogAppender`.
- Dependencies/integration: relies on Log4j 1 APIs and `org.lttng.ust.agent.log4j.LttngLogAppender`.
- Risks/study notes: the comment highlights a subtle dependency on external jars/root logger levels; setting `ALL` is deliberate to stabilize agent tests.

## `sources/lttng-tools/tests/regression/ust/java-log4j/Makefile.am`
- Purpose: packages the Log4j Java test app and its driver script.
- Important symbols/configuration: `TEST_JAVA_LOG4J_AGENT` gates Java compilation/distribution; standard copy and `.class` cleanup hooks.
- Dependencies/integration: Java-agent feature-gated Automake manifest.
- Risks/study notes: no runtime logic here beyond packaging.

## `sources/lttng-tools/tests/regression/ust/java-log4j2/JTestLTTngLog4j2.java`
- Purpose: Log4j2 test app that emits console-only and agent-routed events.
- Important symbols: uses logger names `console-event-1`, `log4j2-event-1`, and `log4j2-event-2`; optional args enable debug and second-logger events.
- Dependencies/integration: behavior depends on external Log4j2 XML configuration files to bind the custom `Lttng` appender and choose its domain.
- Risks/study notes: unlike JUL/Log4j1, appender wiring is entirely config-driven, so the XML files are part of the functional contract.

## `sources/lttng-tools/tests/regression/ust/java-log4j2/Makefile.am`
- Purpose: packages the Log4j2 Java app, its two XML configs, and two domain-specific driver scripts.
- Important symbols/configuration: `TEST_JAVA_LOG4J2_AGENT` gates Java compilation; both `domain-log4j.xml` and `domain-log4j2.xml` are distributed.
- Dependencies/integration: supports testing the same Java app against two different agent domains via different configs.
- Risks/study notes: no compiled native logic, but the config files are essential runtime inputs.

## `sources/lttng-tools/tests/regression/ust/java-log4j2/domain-log4j.xml`
- Purpose: Log4j2 configuration routing `log4j2-event-*` loggers to a custom `Lttng` appender configured for domain `LOG4J`.
- Important symbols/configuration: defines `Console` and `Lttng` appenders, binds only specific named loggers to `Lttng`, and sets root level `debug`.
- Dependencies/integration: used with `JTestLTTngLog4j2.java` to test cross-domain routing through the Log4j agent compatibility path.
- Risks/study notes: the logger-name split is intentional: `console-event-1` should stay off the LTTng appender.

## `sources/lttng-tools/tests/regression/ust/java-log4j2/domain-log4j2.xml`
- Purpose: same structure as `domain-log4j.xml`, but the `Lttng` appender targets domain `LOG4J2`.
- Important symbols/configuration: only the `domain="LOG4J2"` change differentiates agent routing semantics.
- Dependencies/integration: paired with the same Java app to verify domain-specific agent behavior.
- Risks/study notes: useful contrast file when studying how the agent selects tracing domains from logging configuration.

## `sources/lttng-tools/tests/regression/ust/libc-wrapper/Makefile.am`
- Purpose: builds a program linked with `-llttng-ust-libc-wrapper` and packages the Python test.
- Important symbols/configuration: `prog` links `UST_LIBS` plus the libc-wrapper instrumentation library.
- Dependencies/integration: the wrapper library is the actual feature under test; `prog.c` only exercises allocations.
- Risks/study notes: this is a linkage/instrumentation test more than an application logic test.

## `sources/lttng-tools/tests/regression/ust/libc-wrapper/prog.c`
- Purpose: allocation-heavy fixture program for the libc wrapper.
- Important symbols: `N_ITER = 1000`; allocates varying sizes, copies a static string, frees half immediately and the rest later.
- Dependencies/integration: linked against the wrapper library so `malloc`/`free` generate tracepoints.
- Risks/study notes: no direct tracepoint calls appear here; all tracing is via interposition.

## `sources/lttng-tools/tests/regression/ust/libc-wrapper/test_libc-wrapper.py`
- Purpose: verifies that running the wrapped program produces `lttng_ust_libc:malloc` and `lttng_ust_libc:free` events.
- Important symbols: enables `lttng_ust_libc*` rules, runs `prog`, and checks both event counters are non-zero.
- Dependencies/integration: depends on wrapper instrumentation and `bt2` event iteration.
- Risks/study notes: presence-only test; it does not validate counts against `N_ITER`.

## `sources/lttng-tools/tests/regression/ust/linking/Makefile.am`
- Purpose: builds several linkage variants of the same tracepoint-using demo: built-in probes, static provider libraries, optional shared providers, and a no-provider dynamic executable.
- Important symbols/configuration: `demo_builtin`, `demo_static`, optional `demo`, static/shared provider libraries, and `demo_preload`; `TRACEPOINT_PROBE_DYNAMIC_LINKAGE` is enabled for the shared-provider case.
- Dependencies/integration: heavily exercises provider linkage modes, libtool shared module flags, and out-of-tree script distribution.
- Risks/study notes: this directory is explicitly ABI/linkage-oriented. The expectation that `demo` emits zero events unless preloaded is an important integration property.

## `sources/lttng-tools/tests/regression/ust/linking/demo.c`
- Purpose: common demo app that emits a fixed sequence of three providers’ events and payload values.
- Important symbols: emits `ust_tests_demo:starting`, five `ust_tests_demo2:loop`, `ust_tests_demo:done`, and `ust_tests_demo3:done`; optional delay comes from argv.
- Dependencies/integration: includes three provider headers and optionally enables `TRACEPOINT_PROBE_DYNAMIC_LINKAGE` when built for dynamic linkage tests.
- Risks/study notes: the fixed event order and payloads are what `test_linking.py` validates across linkage variants.

## `sources/lttng-tools/tests/regression/ust/linking/test_linking.py`
- Purpose: checks that different linkage strategies produce the expected number of events and correct payload content.
- Important symbols: `validate_event()`, `validate_event_payload_field()`, and `validate_demo2_event()` verify both names and field values; runtime test list includes static, built-in, and optionally preload/shared cases.
- Dependencies/integration: depends on local binaries, `bt2` event iteration, and on the absence of events from bare `demo` when shared providers are not preloaded.
- Risks/study notes: validation is strict about event ordering and stringified payload representations. It also treats any exception during trace reading as diagnostic only, so the final count assertion carries most of the verdict.

## `sources/lttng-tools/tests/regression/ust/linking/tp.c`
- Purpose: probe-definition unit for `ust_tests_demo`.
- Important symbols: `TRACEPOINT_CREATE_PROBES` with `ust_tests_demo.h`.
- Dependencies/integration: compiled into built-in/static/shared provider variants.
- Risks/study notes: standard provider stub.

## `sources/lttng-tools/tests/regression/ust/linking/tp2.c`
- Purpose: probe-definition unit for `ust_tests_demo2`.
- Important symbols: `TRACEPOINT_CREATE_PROBES` with `ust_tests_demo2.h`.
- Dependencies/integration: same linkage-role as `tp.c`, but for the richer loop event provider.
- Risks/study notes: standard provider stub.

## `sources/lttng-tools/tests/regression/ust/linking/tp3.c`
- Purpose: probe-definition unit for `ust_tests_demo3`.
- Important symbols: `TRACEPOINT_CREATE_PROBES` with `ust_tests_demo3.h`.
- Dependencies/integration: completes the three-provider demo set.
- Risks/study notes: standard provider stub.

## `sources/lttng-tools/tests/regression/ust/linking/ust_tests_demo.h`
- Purpose: declares provider `ust_tests_demo` with start/done scalar events.
- Important symbols: events `starting` and `done`, each carrying `int value`, both annotated with `TRACE_CRIT`.
- Dependencies/integration: used by demo linkage variants and event-content validation.
- Risks/study notes: simple schema, but loglevel metadata is part of what different linkage modes must preserve.

## `sources/lttng-tools/tests/regression/ust/linking/ust_tests_demo2.h`
- Purpose: declares the rich `ust_tests_demo2:loop` event used to validate field encoding under different linkage strategies.
- Important symbols: same broad field mix as the high-throughput `tp:tptest` schema; annotated with `TRACE_WARNING`.
- Dependencies/integration: central to payload validation in `test_linking.py`.
- Risks/study notes: because it exercises many field types, it doubles as a linkage-and-decoding regression input.

## `sources/lttng-tools/tests/regression/ust/linking/ust_tests_demo3.h`
- Purpose: declares a second simple provider with `done` event carrying `int value`.
- Important symbols: provider `ust_tests_demo3`, event `done`, loglevel `TRACE_WARNING`.
- Dependencies/integration: proves multiple providers can coexist across the tested linkage modes.
- Risks/study notes: intentionally minimal.

## `sources/lttng-tools/tests/regression/ust/low-throughput/Makefile.am`
- Purpose: builds a slow event generator and packages `test_low_throughput`.
- Important symbols/configuration: `gen-events` built from `main.c`, `tp.c`, `tp.h`; standard out-of-tree copy hooks.
- Dependencies/integration: small compiled fixture plus external test script.
- Risks/study notes: no unusual build logic.

## `sources/lttng-tools/tests/regression/ust/low-throughput/main.c`
- Purpose: emits low-frequency events over a long period to test slow-path tracing behavior.
- Important symbols: worker thread `th_event_minute()` sleeps 60 seconds between iterations for 20 minutes and emits `"one"`, `"ten"`, and `"twenty"` markers according to minute count.
- Dependencies/integration: uses pthreads and the local `tp.h` provider.
- Risks/study notes: the runtime is intentionally very long, so the corresponding harness likely treats this as a specialized/slow regression path.

## `sources/lttng-tools/tests/regression/ust/low-throughput/tp.c`
- Purpose: probe-definition unit for the low-throughput provider.
- Important symbols: `TRACEPOINT_CREATE_PROBES` with `tp.h`.
- Dependencies/integration: paired with `main.c`/`tp.h`.
- Risks/study notes: standard generated-probe source.

## `sources/lttng-tools/tests/regression/ust/low-throughput/tp.h`
- Purpose: declares provider `tp` with a single `slow` event carrying a counter and thread-name string.
- Important symbols: fields `counter` and `th_name`.
- Dependencies/integration: event schema matches the minute-based generator in `main.c`.
- Risks/study notes: minimal header, useful for studying a very simple tracepoint declaration.

## `sources/lttng-tools/tests/regression/ust/multi-lib/Makefile.am`
- Purpose: complex Automake setup for multi-library/provider/callsite upgrade tests using many shared modules and two executable configurations.
- Important symbols/configuration: `exec-with-callsites` vs `exec-without-callsites` toggle `HAS_CALLSITES`; numerous `libprobes_*` libraries build the same probe source with different activation macros; `libcallsites_1/2` vary embedded payload `VALUE`.
- Dependencies/integration: depends on `popt`, `dlopen`/`dlsym` runtime loading, UST shared providers, and local `test_multi_lib`.
- Risks/study notes: this directory is about symbol/probe registration behavior under dynamic loading/unloading. The many nearly identical libraries are deliberate test inputs, not duplication by accident.

## `sources/lttng-tools/tests/regression/ust/multi-lib/callsites.c`
- Purpose: provides a dynamically linked tracepoint callsite library that emits `multi:tp` with a compile-time-selected value.
- Important symbols: defines `TRACEPOINT_DEFINE` and `TRACEPOINT_PROBE_DYNAMIC_LINKAGE`; `VALUE` defaults to `-1` but is overridden by the build for `libcallsites_1/2`; exported `call_tracepoint()` emits the event.
- Dependencies/integration: includes both `callsites.h` and `probes.h`, bridging callsites to provider implementations loaded elsewhere.
- Risks/study notes: dynamic-linkage tracepoint mode is the core behavior under test here.

## `sources/lttng-tools/tests/regression/ust/multi-lib/callsites.h`
- Purpose: public header for the exported `call_tracepoint()` entry point in callsite libraries.
- Important symbols: `LTTNG_EXPORT void call_tracepoint(void);`
- Dependencies/integration: used both by the executable-with-callsites and by dynamically loaded callsite libraries.
- Risks/study notes: tiny but important ABI surface for the upgrade tests.

## `sources/lttng-tools/tests/regression/ust/multi-lib/multi-lib-test.c`
- Purpose: generic runtime harness that loads libraries and executes one of several upgrade/loading scenarios.
- Important symbols: `dl_open_all()` loads arbitrary libraries then executes the local callsite; `upgrade_lib()` simulates provider upgrade with `dlopen`/`dlclose`; `upgrade_callsite()` simulates replacing a library that contains the callsite itself; `-t` selects the scenario via `popt`.
- Dependencies/integration: depends on `dlopen`, `dlsym`, `dlclose`, `popt`, and the `HAS_CALLSITES` build-time split.
- Risks/study notes: behavior is intentionally configuration-dependent, with some test numbers declared “not implemented” depending on `HAS_CALLSITES`. Cleanup is minimal on error paths, which is acceptable for a short-lived test harness.

## `sources/lttng-tools/tests/regression/ust/multi-lib/probes.c`
- Purpose: probe-definition unit for the multi-lib provider set.
- Important symbols: `TRACEPOINT_CREATE_PROBES` with `probes.h`.
- Dependencies/integration: compiled many times into different libraries under different activation macros.
- Risks/study notes: the interesting variation is supplied by compile flags in `Makefile.am`, not by this file’s contents.
