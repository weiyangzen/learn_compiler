## `sources/lttng-tools/src/vendor/optional.hpp`
- Vendored `optional-lite` single-header implementation; provides `nonstd::optional` and aliases to `std::optional` when C++17 `<optional>` is available and selected.
- Key configuration macros are `optional_CONFIG_SELECT_OPTIONAL`, `optional_CONFIG_NO_EXCEPTIONS`, `optional_CONFIG_NO_EXTENSIONS`, and the alignment controls (`optional_CONFIG_MAX_ALIGN_HACK`, `optional_CONFIG_ALIGN_AS`). The header also backfills `in_place` types, feature-detection macros, and SFINAE helpers.
- Core implementation pieces are `detail::storage_t<T>` for manual lifetime management, `nullopt_t`/`nullopt`, `bad_optional_access`, and the templated `optional<T>` with relational operators, `make_optional`, and `std::hash` specialization.
- Integration role is portability insulation for the rest of `lttng-tools`: code can use `nonstd::optional` uniformly across old/new compilers. Main risks are macro-heavy compiler branching, manual storage/alignment code on pre-C++11 paths, and behavior differences between the std-backed and fallback implementations.

## `sources/lttng-tools/tests/Makefile.am`
- Top-level Automake driver for the `tests/` tree.
- `SUBDIRS` is populated only when `BUILD_TESTS` is enabled; otherwise `check-am` prints a configure-time warning instead of running tests. When `HAVE_PGREP` is set, `check-am` runs `tests/utils/warn_processes.sh`.
- `EXTRA_DIST = README.adoc`; `all-local`/`clean-local` copy that file into/out of out-of-tree build directories.
- Integration-wise this is the entry point that decides whether the whole test hierarchy participates in the build. Risk is mostly maintenance duplication: several subtrees repeat the same copy/clean pattern.

## `sources/lttng-tools/tests/destructive/Makefile.am`
- Automake definition for destructive tests; currently exposes the `metadata-regeneration` script as both `noinst_SCRIPTS` and `TESTS`.
- Uses the TAP driver via `tests/utils/tap-driver.sh` and always adds the `warn_processes.sh` post-script.
- `all-local`/`clean-local` support out-of-tree builds by copying the test script into the build dir.
- Integration role is explicit segregation of destructive coverage from normal regression suites. Risk is low-level: test membership is fully manual, so new destructive scripts must be listed in multiple variables.

## `sources/lttng-tools/tests/meta/Makefile.am`
- Defines meta-tests, currently gated to `test_shellcheck` when `HAVE_SHELLCHECK` is true.
- Uses the TAP driver with `LOG_DRIVER_FLAGS = --merge`; `EXTRA_DIST` mirrors `$(TESTS)` so enabled scripts are copied for out-of-tree builds.
- The file’s main integration role is CI hygiene rather than runtime tracing coverage.
- Risk/study note: because `TESTS` is conditional, shellcheck coverage silently disappears when the tool is absent.

## `sources/lttng-tools/tests/perf/Makefile.am`
- Build logic for performance-related tests.
- When `LTTNG_TOOLS_BUILD_WITH_LIBPFM` is enabled, it links `-lpfm`, registers `test_perf_raw`, and builds the helper binary `find_event` from `find_event.c`.
- TAP driver setup matches other test subtrees and includes `warn_processes.sh` as a post-script.
- Integration role is conditional PMU/perf validation; without libpfm this subtree effectively disappears.

## `sources/lttng-tools/tests/perf/find_event.c`
- Small helper program that resolves a PMU event name through libpfm, validates that `perf_event_open()` can use it, and prints the raw event code as `r<hex>`.
- Important flow: `pfm_initialize()` → `pfm_get_os_event_encoding()` → `pfm_get_event_info()` → `perf_event_open()`; exit codes distinguish not found (`1`), not actionable (`2`), and hard error (`255`).
- Depends on Linux perf headers and libpfm (`perfmon/perf_event.h`, `pfmlib_perf_event.h`); its output is consumed by the shell test to build `perf:...:raw:` context strings.
- Visible risks: `close()` is used without including `<unistd.h>`, and `PRIx64` is used without including `<inttypes.h>`, so portability/strict-build failures are plausible.

## `sources/lttng-tools/tests/perf/test_perf_raw.in`
- Shell TAP test for raw perf contexts in both UST and kernel tracing.
- Key helpers are `test_ust_raw()` and `test_kernel_raw()`: each resolves a PMU via `find_event`, creates an LTTng session/channel/event, adds a raw perf context, produces activity, and validates the resulting trace name.
- Depends on `tests/utils/utils.sh`, `lttng`, the `find_event` helper, the test application in `tests/utils/testapp`, and the kernel module `lttng-test` for the kernel path.
- Risks/study notes: flow control and cleanup rely on sourced utility functions rather than traps, and variable quoting is uneven (`test -z $HAVE_LIBPFM`, direct command substitutions), so odd environment values could cause brittle behavior.

## `sources/lttng-tools/tests/regression/Makefile.am`
- Central manifest for the regression suite, splitting tests into parallel `TESTS` and ordered `SERIAL_TESTS`.
- Key configuration: `TEST_EXTENSIONS = .serial`, custom `SERIAL_LOG_DRIVER`, Linux-only `kernel/` subtree, and large conditional expansions under `HAVE_LIBLTTNG_UST_CTL`, Java agent flags, `IS_LINUX`, and `PYTHON_BINDING`.
- Integration role is orchestration: it wires together shell, Python, and compiled helpers across the regression surface and makes concurrency choices explicit.
- Main risk is maintenance complexity: test membership is duplicated by hand, and the gating matrix is large enough that missing a condition or path update would be easy.

## `sources/lttng-tools/tests/regression/kernel/Makefile.am`
- Kernel regression subtree build file.
- Lists kernel test scripts in `EXTRA_DIST` and builds the `select_poll_epoll` helper from `select_poll_epoll.cpp`, linking `libcommon-lgpl` and `popt`.
- Notable configuration is `-fno-stack-protector` for `select_poll_epoll`, matching the source’s intentional overflow/stack-smash scenarios.
- Integration role is packaging both Python/shell validators and the compiled syscall-exerciser used by trace-format/kernel instrumentation tests.

## `sources/lttng-tools/tests/regression/kernel/select_poll_epoll.cpp`
- Large negative/edge-case syscall exerciser for `select`, `pselect6`, `poll`, `ppoll`, `epoll_wait`, and `epoll_pwait`, including invalid pointers, invalid FDs, overflow-sized arrays, concurrent buffer mutation, and `munmap()` races.
- Main symbols are the `test_cases[]` table, `run_working_cases()`, many `test_*` helpers, and the CLI in `main()` built on `popt`; validation metadata is emitted as JSON into a file.
- Depends on Linux syscall interfaces, pthreads, `popt`, and local logging/time helpers from `src/common`. The paired Python validator consumes the trace plus the emitted validation file.
- Visible risks: the source intentionally invokes UB/crash scenarios, so build flags and runtime isolation matter; the `#ifdef sys_pselect6_time64`/`sys_ppoll_time64` branches look typo-prone against the later `SYS_*` usage, which likely suppresses the intended time64 paths.

## `sources/lttng-tools/tests/regression/kernel/test_event_disable.py`
- Python regression suite for kernel event disable semantics using the in-tree `lttngtest` client API.
- Tests cover disabling one named event, disabling all rules, erroring on non-existent rules, re-enabling after disable, and disabling multiple syscall rules that share a name but differ by filter.
- Depends on `lttngtest`, root privileges, and a sessiond-enabled environment with kernel tracing available.
- Integration role is high-level API/CLI behavior validation for rule state transitions; study note is that it checks rule-list state rather than emitted trace contents.

## `sources/lttng-tools/tests/regression/kernel/test_high_throughput.py`
- Stress test that verifies `received + discarded == expected` under heavy kernel tracepoint load.
- Creates a kernel session, pins the test process to one CPU with `taskset`, loads `lttng-test`, concurrently writes to `/proc/lttng-test-recursive-event`, then counts `bt2` event and discarded-event messages.
- Dependencies are `lttngtest`, `bt2`, the kernel module, and a kernel-enabled test environment.
- Visible risks: it uses private Babeltrace classes (`bt2._EventMessageConst`, `bt2._DiscardedEventsMessageConst`) and has a stray `print(test_utils_import_path)`, so output stability and future bt2 compatibility are weak points.

## `sources/lttng-tools/tests/regression/kernel/validate_select_poll_epoll.py`
- Trace validator for the `select_poll_epoll` helper; parses the trace, dispatches per-event handlers dynamically, and checks payload fields against expectations derived from a JSON validation file.
- Core design is `TraceParser` plus specialized subclasses like `WorkingCases`, `PpollBig`, `PselectInvalidPointer`, and `EpollPwaitIntMax`, each populating `self.expect` and `self.recorded_values`.
- Depends on `bt2`, the validation JSON emitted by the C++ helper, and knowledge of kernel syscall tracepoint field layouts.
- Integration role is semantic trace verification rather than test generation. Risks are reliance on bt2 private message classes and tight coupling to event-field names/array truncation behavior, which can be architecture-specific.

## `sources/lttng-tools/tests/regression/tools/Makefile.am`
- Main build/distribution manifest for regression helper programs, shared-object shims, and large numbers of scripts in `tests/regression/tools`.
- Important configuration includes `FORCE_SHARED_LIB_OPTIONS` for LD_PRELOAD-style helper libraries, `LIB_COMMON_GPL`, `LIB_LTTNG_CTL`, `LIBTAP`, conditional `NO_SHARED` branches, and the large `noinst_PROGRAMS`/`noinst_SCRIPTS` inventories.
- Integration role is broad: it supplies compiled helpers for health, live, notification, rotation, and trigger tests while also copying all scripts/config fixtures into out-of-tree build directories.
- Risk/study note: this file is highly manual and cross-cuts many subsystems, so missing one filename or build flag can silently break specific tests without obvious locality.

## `sources/lttng-tools/tests/regression/tools/REUSE.toml`
- REUSE metadata file for licensing annotations of a few expectation files under `trace-format/`.
- It marks those files as `CC0-1.0` with aggregate precedence and 2026 EfficiOS copyright text.
- Integration role is compliance/documentation, not runtime behavior.
- Study note: only the listed expectation files are covered here; this is a targeted override rather than broad test-tree licensing metadata.

## `sources/lttng-tools/tests/regression/tools/channel/test_channel_allocation_policy_per_channel.py`
- Functional test suite for `enable-channel --buffer-allocation=per-channel` across normal, snapshot, and live sessions.
- Key checks: single stream creation, absence of implicit `cpu_id`, correctness when `cpu_id` is added explicitly, and rejection in the kernel domain. Helpers like `trace_stream_count()` and `trace_stream_all_context_values()` inspect filesystem output and decoded bt2 events.
- Depends on `lttngtest`, `bt2`, live viewer support, relayd for live mode, and the wait-trace test application.
- Visible risks: helper `make_ust_per_channel_buffers_or_fail()` implicitly uses global `tap`, streamed-session output discovery relies on a filename-prefix heuristic, and `run_test()` unconditionally destroys `session` in `finally`, which is fragile if creation fails early.

## `sources/lttng-tools/tests/regression/tools/channel/test_channel_allocation_policy_per_cpu.py`
- Focused test for `--buffer-allocation=per-cpu`, specifically that `cpu_id` is implicitly present and cannot be added again.
- Creates a UST session/channel through `lttngtest`, then expects `add_context(CPUidContextType())` to fail with a specific error string.
- Integration role is narrow behavioral coverage of the new allocation policy semantics.
- Risks/study notes: like the per-channel test, it relies on a global `tap` inside `make_ust_per_cpu_buffers_or_fail()` and uses unconditional `session.destroy()` in `finally`, creating hidden coupling to module globals.

## `sources/lttng-tools/tests/regression/tools/channel/test_channel_watchdog_timer.py`
- Test suite for the channel watchdog timer feature.
- It checks domain/ownership restrictions, validates `lttng list` MI output through `session_watchdog_timer_interval_value()`, and verifies save/load persistence of the `watchdog_timer_interval` attribute.
- Depends on `lttngtest` and direct parsing of machine-interface XML through private helpers like `_mi_get_in_element`.
- Visible risks: `test_domain_and_ownership()` creates multiple sessions without local destruction, so cleanup is deferred to the outer loop, and correctness is asserted mostly via MI metadata rather than end-to-end runtime behavior.

## `sources/lttng-tools/tests/regression/tools/channel/test_cli_legacy_channel_buffering_policies.py`
- CLI compatibility test ensuring legacy options (`--buffers-uid`, `--buffers-pid`, `--buffers-global`) still map to the same domain buffer types as the newer `--buffer-ownership=...` syntax.
- `do_test_cli_buffer_ownership()` creates two channels with the legacy/new spellings, then parses session MI XML to confirm shared domain membership and the expected `buffer_type`.
- Depends on `lttngtest`’s raw command runner and XML helpers; kernel coverage is gated on `run_kernel_tests()`.
- Risk/study note: assertions are tied to MI schema strings like `PER_UID`/`GLOBAL`, and the helper also relies on module-global `tap` rather than explicit parameter passing.

## `sources/lttng-tools/tests/regression/tools/clear/test_disallow.py`
- Minimal regression test for relayd-side refusal of `lttng clear` when `LTTNG_RELAYD_DISALLOW_CLEAR=1`.
- Creates a network-output user-space session, starts tracing, then expects `session.clear()` to raise.
- Depends on `lttngtest`, relayd/sessiond, and a live network output configuration.
- Visible risks: exception handling is a bare `except`, so unrelated failures are treated as success, and the imported `bt2` module is unused.

## `sources/lttng-tools/tests/regression/tools/clear/test_live_hang.py`
- Regression for a live-viewer hang scenario after destroying a cleared session with no data.
- Flow is: create live session, enable UST events, start/stop/clear session, connect a live viewer, destroy the session, and assert the viewer exits.
- Depends on `lttngtest`, relayd/live viewer support, and the wait-trace test application.
- Study note: coverage is intentionally behavioral and coarse; it does not inspect trace contents, only that the live client terminates, and several imports (`socket`, `subprocess`, `bt2`) are unused.

## `sources/lttng-tools/tests/regression/tools/clear/test_ust.py`
- Large matrix test for `lttng clear` across local, streaming, live, and snapshot sessions, with both `PerUID` and `PerPID` buffer sharing, optional double-clear, rotations, and stop-before-clear variants.
- Important helpers are `do_clear()` and `compare_expected_event_count_tuples()`. Each test sets up a session, generates events via the wait-trace app, invokes clear/rotate sequences, and validates resulting event counts using `lttngtest.count_events()` or live viewer message counts.
- Dependencies include `lttngtest`, relayd/live viewer support, snapshot support, and the test application’s coordination hooks (`wait_before_exit`, `wait_before_last_event`, `touch_*` files).
- Visible risks: the combinatorial matrix is large and expensive, several tests are partially skipped by argument combinations, and `test_ust_local_no_event()` contains an orphan `tap.test` line, so its “trace directory should be empty” comment is not actually enforced.

## `sources/lttng-tools/tests/regression/tools/clear/test_ust_multi_user.py`
- Snapshot-based destructive test that verifies `lttng clear` empties per-UID buffers even when multiple users have traced applications.
- Creates dummy users, runs one traced app per user, confirms snapshot counts before and after the app runs, clears the session, and checks that a later snapshot is empty.
- Depends on root plus destructive-test enablement, `lttngtest.create_dummy_user()`, snapshot sessions, and per-UID UST buffering.
- Study note: the test assumes `create_dummy_user()` returns `(uid, user)` tuples and validates only aggregate counts, not per-user stream identity.

## `sources/lttng-tools/tests/regression/tools/client/test_add_trigger.py`
- CLI/API regression suite for `lttng add-trigger`, covering invalid/valid session-consumed-size, channel-buffer-usage, and session-rotation conditions.
- Uses `client._run_cmd()` heavily, then parses `list-triggers` MI XML to verify condition type names, thresholds, session/channel names, and domain strings.
- Depends on `lttngtest`, MI XML namespace stability, and kernel-domain availability for part of the buffer-usage matrix.
- Risks: the suite is tightly coupled to exact MI tag names and text formatting, and some cleanup/error paths assume trigger naming or broad `RuntimeError` handling rather than checking more specific diagnostics.

## `sources/lttng-tools/tests/regression/tools/client/test_event_rule_listing.py`
- Small regression that ensures multiple UST recording rules that differ only by log-level rule type are preserved and listed distinctly.
- Key objects are `LogLevelRuleExactly`, `LogLevelRuleAsSevereAs`, and three `UserTracepointEventRule` instances; success is a count of matching rules returned by `channel.recording_rules`.
- Depends on `lttngtest` session/channel abstractions rather than raw CLI parsing.
- Visible risks/study notes: the script carries many unused imports, launches a test application it never drives, and verifies rule presence only structurally, not via emitted events.

## `sources/lttng-tools/tests/regression/tools/client/test_reclaim_memory.py`
- Validates the `lttng reclaim-memory` command in both blocking and `--no-wait` modes.
- Sets up a UST session/channel, triggers a test app, invokes `reclaim-memory -u <channel>`, and parses MI XML to ensure the target channel reports a numeric `reclaimed_subbuffers` value.
- Depends on `lttngtest`, MI XML stability, and the in-tree wait-trace test app.
- Study note: this is mainly a command/MI contract test; it does not assert a specific reclaimed count, only that the field exists and is parseable.

## `sources/lttng-tools/tests/regression/tools/client/test_session_commands.py`
- Broad regression suite for CLI session lifecycle commands: `start`, `stop`, and `destroy`, each exercised with exact session names, `--glob`, and `--all`.
- The `SessionSet` mapping creates uniquely named sessions from prefixes, and each test checks resulting `session.is_active` states or remaining session listings after command execution.
- Depends on `lttngtest` client/session abstractions and repeated fresh `test_environment()` instances to isolate command families.
- Visible risks: `SessionSet` reaches for a module-global `test_env` instead of receiving it explicitly, so helper correctness depends on external scope; otherwise the suite is a good study source for expected idempotency/no-match behavior of session commands.
