## `sources/lttng-tools/tests/utils/lttngtest/environment.py`
Purpose: test harness for spawning isolated LTTng environments, helper daemons, traced test apps, and Babeltrace-based trace inspection. It is the operational core behind Python tests.

Important symbols/configuration: `TemporaryDirectory` preserves or deletes temp trees based on `LTTNG_TEST_PRESERVE_TEST_ENV*`; `_Environment` creates temporary `LTTNG_HOME`/`LTTNG_RUNDIR`, launches `lttng-sessiond` and `lttng-relayd`, tracks dummy users/groups, and exposes paths/ports; `_WaitTraceTestApplication` and `WaitTraceTestApplicationGroup` coordinate trace emission using filesystem sync points; `_LiveViewer` drives `bt2` live sessions and connection polling; helpers like `count_events`, `parallel_count_events`, `validate_trace`, `kernel_module`, `online_cpus`, and `test_environment()` support trace verification and scoped cleanup.

Dependencies/integration: heavy dependence on `bt2`, `subprocess`, filesystem sync files, repo-built binaries under `src/bin/...` and `tests/utils/testapp/...`, plus external tools such as `ldd`, `runuser`, `taskset`, `modprobe`, `useradd`, `groupadd`, `gdbserver`, and `gdb`. It integrates directly with `logger._Logger` and is the environment backend consumed by `lttng.py`.

Risks: pervasive destructor-based cleanup (`__del__`) is timing/interpreter-shutdown sensitive; several constructors use `tempfile.mktemp`, which is race-prone; busy-wait polling is common; `taskset_anycpu()` can spin forever on repeated failure; `create_dummy_user/group()` and kernel-module handling are destructive and privilege-sensitive; one obvious bug is `_launch_lttng_relayd()` raising with `stderr.read()` even though only `_ldd.stderr` exists in scope.

Study notes: this file also documents many test control contracts through env vars (`LTTNG_TEST_VERBOSE_*`, `TEST_NO_SESSIOND`, `LTTNG_SESSIOND_ENV_VARS`, `LTTNG_RELAYD_ENV_VARS`, teardown timeout knobs). For ABI/tooling relevance, note the explicit sessiond XSD path injection and the use of Babeltrace message classes to count event and discarded-event messages.

## `sources/lttng-tools/tests/utils/lttngtest/logger.py`
Purpose: minimal injectable logging mixin for the test utilities.

Important symbols/configuration: `_Logger` stores an optional callable, `_log()` forwards messages if present, and `logger` exposes the callable.

Dependencies/integration: imported by `environment.py` and `lttng.py` to give threaded process consumers and controllers a shared logging interface.

Risks: intentionally tiny; no formatting, synchronization, or failure isolation around the callback.

Study notes: this is a pure adapter layer, so most behavior comes from callers deciding when to emit logs.

## `sources/lttng-tools/tests/utils/lttngtest/lttng.py`
Purpose: concrete `lttngctl.Controller` implementation backed by the `lttng` CLI plus MI XML parsing.

Important symbols/configuration: mapping helpers convert abstract domains, contexts, and log levels to CLI/MI names; `_Channel` wraps channel-level commands like `enable-event`, `disable-event`, and context addition; `_ProcessAttributeTracker` models tracker state by querying MI XML and interpreting missing/present elements as policy states; `_Session` wraps session lifecycle, channel creation, rotation, snapshot, regeneration, agent-domain recording rules, and MI-based introspection; `LTTngClient` executes the CLI with `LTTNG_HOME`/`LTTNG_RUNDIR` from `environment._Environment`, defaults `LTTNG_SESSION_CONFIG_XSD_PATH`, and parses MI namespace `{https://lttng.org/xml/ns/lttng-mi}`.

Dependencies/integration: depends on abstract types from `lttngctl.py`, on `environment.py` for paths/env, and on the repo-built client binary. XML parsing is central to listing sessions, channels, rules, and tracker state.

Risks: command construction mixes safe `shlex.quote` paths with hand-built strings in some places; MI parsing assumes exact schema/tag names and often raises `InvalidMI` on missing elements; `_Session.add_context()` is a stub; `list_session_raw()` raises using `session_mi.tag` on an error path where `session_mi` is undefined; probe/function event parsing maps `event_name` and `symbol_name` to the same MI `name`, which may hide distinctions if MI ever encodes them separately.

Study notes: this file is the boundary between abstract test intent and concrete CLI semantics. Pay attention to agent domains vs explicit-channel domains; that split drives much of the API design.

## `sources/lttng-tools/tests/utils/lttngtest/lttngctl.py`
Purpose: abstract control model for LTTng test code: domains, event rules, sessions, channels, trackers, output locations, and controller APIs.

Important symbols/configuration: enums for `TracingDomain`, buffering policies, preallocation, loss mode, regeneration target, and trace format; context types like `VpidContextType` and `JavaApplicationContextType`; event rule hierarchy for UST/kernel/syscall/kprobe/function and agent log-level-aware rules; `Session`, `Channel`, `ProcessAttributeTracker`, and `Controller` ABCs define the contract the CLI wrapper must satisfy.

Dependencies/integration: used by `lttng.py` as the authoritative type system. Random name generation helpers are shared by session/channel defaults.

Risks: some ABCs/documentation describe features not fully implemented by the CLI backend, so interface completeness exceeds implementation completeness; `KernelTracepointEventRule.__init__` forwarding `**locals()` works only because parent parameter names match and may be brittle to refactors.

Study notes: equality semantics on tracepoint rules are implemented carefully to let tests compare configured rules round-trip through MI. Agent domains are explicitly marked via `TracingDomain.is_agent`.

## `sources/lttng-tools/tests/utils/lttngtest/tap_generator.py`
Purpose: pure-Python TAP emitter for tests, with timed cases, skip/bailout handling, and context-manager helpers.

Important symbols/configuration: `_get_time_ns()` uses `time.monotonic`; `MissingPlatformRequirementAction` governs skip vs bailout policy; `TestCase` wraps per-case result state; `TapGenerator` prints the plan lazily, tracks failures, emits YAML timing blocks when `LTTNG_TESTS_TAP_AUTOTIME` is not `0`, preserves test environments on failure by setting `LTTNG_TEST_PRESERVE_TEST_ENV`, and offers `case()`/`case_raises()` context managers.

Dependencies/integration: standalone except for `os`, `sys`, and environment variables. Meant to match the TAP conventions consumed by `tap-driver.sh`.

Risks: destructor-based bailout on missing tests (`__del__`) can fire during abnormal interpreter shutdown; `skip_all()` uses `_print`, which itself emits a normal plan first, so the resulting output path for `1..0` relies on the current control flow and is subtle.

Study notes: the missing-platform behavior mirrors shell TAP helpers, so cross-language tests share policy knobs.

## `sources/lttng-tools/tests/utils/parse-callstack.py`
Purpose: post-process Babeltrace CLI output lines containing recorded callstack contexts and assert presence of expected functions.

Important symbols/configuration: `addr2line()` resolves userspace addresses to function names with inlining expansion; `extract_user_func_names()` parses `callstack_user`; `extract_kernel_func_names()` bisects `/proc/kallsyms` addresses for `callstack_kernel`; regexes `user_cs_rexp` and `kernel_cs_rexp` extract the context array from a single Babeltrace text line; `main()` chooses `--kernel` or `--user EXE`.

Dependencies/integration: depends on external `addr2line`, readable `/proc/kallsyms`, and Babeltrace CLI text formatting. This is tooling around symbol resolution rather than tracing itself.

Risks: regexes are brittle against output format changes; `if sys.argv[argc] in "--kernel"` / `in "--user"` uses substring membership rather than equality and can misclassify short inputs; kernel symbol lookup picks the nearest lower symbol without validating range; only the first stdin line is considered.

Study notes: this script is ABI/tooling relevant because it assumes stable address-to-symbol mapping and specific non-PIE testapp build behavior.

## `sources/lttng-tools/tests/utils/tap-driver.sh`
Purpose: Automake TAP driver adapted for the LTTng test suite, responsible for running tests, capturing TAP, writing `.trs` metadata, and preserving/removing per-test LTTng log directories.

Important symbols/configuration: CLI options such as `--log-file`, `--trs-file`, `--expect-failure`, `--merge`, `--ignore-exit`, and `--comments`; `TIME_SCRIPT` points to `tests/utils/tap/clock`; environment variable `LTTNG_CURRENT_TEST` identifies the running test; optional `${log_file}.d` is created and exported as `LTTNG_TEST_LOG_DIR`; the embedded AWK parser computes result classes (`PASS`, `FAIL`, `XFAIL`, `XPASS`, `SKIP`, `ERROR`) and writes recheck/copy-in-log metadata.

Dependencies/integration: orchestrates shell test commands, AWK, `stdbuf`, `realpath`, and the compiled `clock` utility. It is the bridge between raw TAP producers and Automake’s result bookkeeping.

Risks: large embedded AWK logic is format-sensitive and hard to modify safely; the driver relies on the last pipeline line being the numeric exit status; buffering/merge behavior is delicate; cleanup of `LTTNG_TEST_LOG_DIR` only happens on zero exit status.

Study notes: LTTng-specific customization is mainly the per-test log directory export and automatic timing integration, not the TAP parser itself.

## `sources/lttng-tools/tests/utils/tap/clock.cpp`
Purpose: tiny monotonic clock helper used by TAP shell tooling to print high-resolution elapsed time.

Important symbols/configuration: `lttng_clock_gettime(CLOCK_MONOTONIC, &t)` and `fmt::print("{}.{:09d}\n", ...)`.

Dependencies/integration: depends on internal `common/time.hpp` and `common/format.hpp`; invoked by `tap-driver.sh` and `tap.sh` for timing blocks.

Risks: returns raw clock-gettime error code and prints nothing on failure, so callers must tolerate empty output or failure propagation.

Study notes: this avoids shell/date portability issues and aligns TAP timing with the project’s own clock wrapper.

## `sources/lttng-tools/tests/utils/tap/tap.c`
Purpose: C TAP library used by native test binaries.

Important symbols/configuration: global counters (`test_count`, `e_tests`, `failures`, `todo`, etc.); `_gen_result()` emits `ok`/`not ok`, escapes `#`, prints TODO directives, and appends YAML timing via `_output_test_time()`; `_tap_init()` sets unbuffered stdout and reads `LTTNG_TESTS_TAP_AUTOTIME`; planning helpers `plan_tests`, `plan_no_plan`, `plan_skip_all`; diagnostics `diag`, `diag_multiline`; skip/TODO helpers; `exit_status()` and `atexit` `_cleanup()` enforce plan accounting.

Dependencies/integration: depends on `tap.h`, `common/compat/time.hpp`, internal timing helpers, and optionally `pthread` for output locking.

Risks: global mutable state makes reuse within one process strictly single-test-suite; TODO accounting deliberately decrements failures, so misuse can mask real failures; `diag_multiline()` only emits complete newline-terminated segments, so a trailing partial line is ignored.

Study notes: timing blocks mimic the Python and shell TAP emitters, keeping result format consistent across languages.

## `sources/lttng-tools/tests/utils/tap/tap.h`
Purpose: public C/C++ header for the TAP C library.

Important symbols/configuration: variadic macros `ok`, `ok1`, `pass`, `fail`, `skip_start`/`skip_end`; GCC/C99 branches for variadic macro compatibility; `TAP_PRINTF_FORMAT` handles MinGW printf annotations; declarations for planning, diagnostics, skip, TODO, timing, and exit-status functions.

Dependencies/integration: paired with `tap.c`, included by native tests. Macro expansion captures `__func__`, `__FILE__`, and `__LINE__` for richer failure diagnostics.

Risks: relies on compiler-specific variadic macro behavior and GNU format attributes; unsupported compilers hard-error.

Study notes: `skip_start`/`skip_end` are structured as a loop-friendly control macro, so call sites must follow the intended `continue` pattern.

## `sources/lttng-tools/tests/utils/tap/tap.sh`
Purpose: Bash TAP helper library for shell tests.

Important symbols/configuration: plan functions (`plan_tests`, `plan_no_plan`, `plan_skip_all`), assertions (`ok`, `okx`, `is`, `isnt`, `like`, `unlike`, `pass`, `fail`), skip/TODO/diag helpers, timing via compiled `clock`, and `_exit` trap-based finalization. `missing_platform_requirement()` maps environment policy to skip-all or bailout.

Dependencies/integration: consumed by bash tests; mirrors semantics of the C and Python TAP emitters and shares `LTTNG_TESTS_TAP_AUTOTIME`.

Risks: option parsing appears buggy (`case $_opt` instead of `$opt`), though this path may be unused; `pass()` calls `ok 0` and `fail()` calls `ok 1`, matching this file’s convention where nonzero means failure, but it is easy to misread; `_cleanup()` diagnostics have awkward plural handling.

Study notes: this is mostly compatibility glue, but timing output and exit accounting are important for matching the driver’s TAP expectations.

## `sources/lttng-tools/tests/utils/testapp/Makefile.am`
Purpose: Automake build description for the suite of test applications and helper libraries.

Important symbols/configuration: conditional builds under `HAVE_LIBLTTNG_UST_CTL`, `HAVE_MODULES_USERSPACE_CALLSTACK_CONTEXT`, `IS_LINUX`, and `TEST_SDT_UPROBE`; reusable warning suppression for tracepoint-generated code; many-event-class code generation controlled by `MANY_EVENTS_NUM_EVENTS_PER_SOURCE`; static `gen-many-event-classes` links against ten generated probe libraries; special linker flags such as `-static`, `-no-pie`, and `-shared -module -avoid-version`; `libdynsym.strip-stamp` post-process strips the shared object; DTrace rules generate `foobar_provider.h/.o`.

Dependencies/integration: ties test binaries to repo libraries (`liblttng-ctl`, `libcommon-lgpl`, `libtestutils`, `argpar`), UST libs, `popt`, DTrace, and Python code generation. It defines exactly which helper binaries `environment.py` can launch.

Risks: build graph is complex and condition-heavy; generated-source lists are manual and must stay synchronized with the generator; static linking of `gen-many-event-classes` is notable and may expose portability/linker issues.

Study notes: for tooling/ABI work, this file is the authoritative map from helper source to produced binary and reveals which tests depend on predictable symbol addresses or generated tracepoint providers.

## `sources/lttng-tools/tests/utils/testapp/gen-data-pending.cpp`
Purpose: thin CLI wrapper around `lttng_data_pending()`.

Important symbols/configuration: `assert(argc >= 2)` and direct call `lttng_data_pending(argv[1])`.

Dependencies/integration: links against `liblttng-ctl`; likely used by tests probing consumer flush/data-pending semantics.

Risks: ignores the function return value and uses `assert` for argument validation, so release builds may accept missing args poorly.

Study notes: intentionally minimal; its value is exposing a library call as a testable process boundary.

## `sources/lttng-tools/tests/utils/testapp/gen-kernel-test-events.c`
Purpose: helper process that waits for a sync file, then writes a requested event count to `/proc/lttng-test-filter-event` to trigger kernel-side test events.

Important symbols/configuration: `LTTNG_MODULES_FILE`, `wait_on_file(start_file)`, `open`/`write`/`close`, and CLI `PATH_WAIT_FILE NR_EVENTS`.

Dependencies/integration: depends on `utils.h` wait helper and on a kernel test module exposing `/proc/lttng-test-filter-event`.

Risks: procfs path is hard-coded and Linux-specific; failure modes are basic `perror`; correctness depends on the kernel module contract that the write payload is a NUL-terminated count string.

Study notes: this is specifically for kernel tracer tests and PID tracker scenarios where event generation must be externally synchronized.

## `sources/lttng-tools/tests/utils/testapp/gen-many-event-classes/gen-many-event-classes.cpp`
Purpose: configurable UST test application that emits many tracepoint classes across multiple generated providers, with rich file-based synchronization.

Important symbols/configuration: `app_config` captures iteration count, wait duration, sync file paths, per-iteration gating, and optional end-event emission; `parse_arguments()` uses `argpar`; `run_application()` coordinates ready/start/last/exit sync points and calls `emit_all_events()` or `emit_one_event()`; `should_quit` and `set_signal_handler()` come from `signal-helper.hpp`.

Dependencies/integration: built with generated `emit-events.*`, internal exception/fmt/optional utilities, and test `utils.h`. `environment.py` launches this binary for multi-event-class scenarios.

Risks: argument parsing uses `std::atoi`, so invalid numeric input silently becomes `0`; synchronization is entirely file-based and busy-wait dependent; if `after_each_iter` deletion fails, later iterations stall.

Study notes: this binary is tailored for stressing event-rule scale and multi-provider emission, not just raw event count.

## `sources/lttng-tools/tests/utils/testapp/gen-many-event-classes/generate_many_event_classes.py`
Purpose: code generator for the many-event-classes testapp’s tracepoint providers and emit wrappers.

Important symbols/configuration: `generate_instrumentation_h/c()` emit LTTng UST provider definitions and probe source files; `generate_emit_events_h/c()` emits wrapper functions that call every generated tracepoint; CLI args `--output-dir`, `--event-class-count`, and `--event-source-count`.

Dependencies/integration: invoked from `Makefile.am`; generated headers use `lttng/tracepoint.h` and `tracepoint-event.h`. Licensing intentionally differs: generated headers get MIT in some paths, generated C files default to GPL-2.0-only.

Risks: generator writes files directly without atomic replacement; tracepoint macro naming is string-formatted and must stay aligned with the manual library list in `Makefile.am`; mixed SPDX defaults are easy to overlook.

Study notes: this script defines the effective scale of the stress workload. `emit_all_events()` iterates event-source-major then event-class-minor.

## `sources/lttng-tools/tests/utils/testapp/gen-ns-events.cpp`
Purpose: namespace-related test helper that unshares a requested namespace and coordinates pre/post-unshare synchronization.

Important symbols/configuration: popt options `--ns`, `--before`, `--after`, `--signal`, `--debug`; compatibility `CLONE_NEW*` defines for older libc headers; `get_ns_inum()` reads namespace inode numbers from `/proc/thread-self/ns/...` or `/proc/self/task/...`; `unshare_and_emit_events()` performs the actual `unshare()` and sync-file protocol.

Dependencies/integration: depends on `signal-helper.hpp`, `utils.h`, `popt`, Linux namespace APIs, and internal `lttng_gettid()`.

Risks: despite the name, it does not itself emit tracepoints in the visible code; its role is to change namespace state so traced syscalls/UST activity elsewhere can observe it. The fallback `snprintf` path building `"/proc/self/task/%d/%s/net"` looks suspicious and may be malformed for non-net namespaces.

Study notes: tests invoking `user` namespace are expected to fail for multithreaded UST cases, and the file documents that explicitly.

## `sources/lttng-tools/tests/utils/testapp/gen-py-events.py`
Purpose: Python logging test application for LTTng UST Python-agent scenarios.

Important symbols/configuration: imports `lttngust`, creates loggers `python-ev-test1` and `python-ev-test2`, CLI options for iteration count, wait duration, firing debug/second events, and ready/go synchronization files; main loop emits `INFO` events and optional `DEBUG` events.

Dependencies/integration: depends on the `lttngust` Python package and standard `logging`. Built/packaged as a copied script by `Makefile.am`.

Risks: synchronization polling uses coarse `0.5s` sleep; any `ImportError` aborts immediately; ready/go file contract is strict and enforced with pre-existence checks.

Study notes: agent-domain tests can use this to verify logger-name matching, log-level filtering, and synchronized startup.

## `sources/lttng-tools/tests/utils/testapp/gen-syscall-events-callstack.c`
Purpose: generate a predictable userspace call chain ending in a raw `gettid` syscall, for callstack-context tests.

Important symbols/configuration: `nooptimization` attribute prevents inlining/optimization; raw assembly implementations of `my_gettid()` for `x86_64` and `i386`; function chain `fct_a -> fct_b -> fct_c -> my_gettid`; waits on a start file before running.

Dependencies/integration: depends on `utils.h` and architecture-specific syscall ABI details. `Makefile.am` disables PIE and omits frame-pointer omission for this binary to stabilize stack resolution.

Risks: architecture support is intentionally narrow; stack-shape assumptions are fragile under toolchain changes; global `volatile int val` is used to inhibit optimization but still depends on compiler behavior.

Study notes: this file pairs directly with `parse-callstack.py`; together they create a controlled symbol-resolution test.

## `sources/lttng-tools/tests/utils/testapp/gen-syscall-events.cpp`
Purpose: syscall generator for kernel tracing tests, focused on predictable `openat`/`read`/`close` activity and safe string-argument capture.

Important symbols/configuration: `prefault_string()` touches one byte per page to fault-in string pages before tracing; `open_read_close()` issues raw syscalls rather than libc wrappers; main waits on a start file, then operates on two supplied paths.

Dependencies/integration: depends on `utils.h`, `common/error.hpp` macros for logging, and raw `syscall(2)`. Used where PID tracking or syscall argument capture is under test.

Risks: `prefault_string()` advances by page size, so it assumes NUL-terminated readable input and is only a mitigation, not a correctness guarantee; tracing expectations depend on specific syscall numbers and wrapper bypass.

Study notes: the comment explicitly documents a known tracer limitation around page faults during syscall argument capture.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/01-c-tp-before-define.c`
Purpose: C translation unit that emits tracepoints from constructor/destructor functions before the provider definition TU is compiled in another file.

Important symbols/configuration: constructor `test_constructor1()` and destructor `test_destructor1()` each call `tracepoint(tp, ...)` after including `tp.h`.

Dependencies/integration: participates in a multi-TU constructor/destructor ordering test for UST tracepoints.

Risks: correctness depends on provider symbol resolution across translation units and constructor ordering guarantees.

Study notes: this file specifically exercises “across units before define” behavior for C.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/01-tp-before-define.cpp`
Purpose: C++ counterpart to the previous file, combining constructor/destructor tracepoints with a global object instance before provider definition in another TU.

Important symbols/configuration: constructor/destructor tracepoint calls plus `Obj g_obj_across_units_before_define(...)`.

Dependencies/integration: depends on `obj.h` and `tp.h`; helps test interactions between static object lifetime hooks and tracepoint availability.

Risks: static initialization order across units is inherently subtle.

Study notes: compares C++ global-object-triggered behavior against plain constructor attributes.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/02-c-define-tp.c`
Purpose: C TU that both defines the tracepoint provider (`TRACEPOINT_DEFINE`) and emits tracepoints before and after the definition point via constructors/destructors.

Important symbols/configuration: pre-definition constructor/destructor call helper functions; `#define TRACEPOINT_DEFINE` before including `tp.h`; post-definition constructor/destructor call tracepoints directly.

Dependencies/integration: central provider-definition TU for the constructor/destructor test matrix.

Risks: intended to probe whether tracepoints are callable both before and after provider-definition code within one TU.

Study notes: this file exercises “same unit before define” and “same unit after define” cases for C.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/02-define-tp.cpp`
Purpose: C++ version of the same-unit provider-definition test, adding global `Obj` instances on both sides of `TRACEPOINT_DEFINE`.

Important symbols/configuration: `Obj g_obj_same_unit_before_define`, `Obj g_obj_same_unit_after_define`, helper-call constructors/destructors before define, direct tracepoint constructors/destructors after define.

Dependencies/integration: depends on `obj.h` and `tp.h`; tests C++ object construction/destruction around provider-definition placement.

Risks: same static initialization/destruction ordering concerns as the other C++ constructor tests.

Study notes: useful for studying how tracepoint registration interacts with C++ TU initialization phases.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/03-c-tp-after-define.c`
Purpose: C TU emitting constructor/destructor tracepoints from a translation unit that is compiled after the provider-definition TU.

Important symbols/configuration: `test_constructor3()` / `test_destructor3()` call `tracepoint(tp, constructor_c_across_units_after_define)` and matching destructor event.

Dependencies/integration: complements `02-c-define-tp.c` in the across-unit-after-define scenario.

Risks: again depends on inter-TU provider linkage and constructor execution order.

Study notes: this is the “after define” mirror of file 01 for C.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/03-tp-after-define.cpp`
Purpose: C++ counterpart for across-unit-after-define constructor/destructor tracepoint behavior.

Important symbols/configuration: constructor/destructor tracepoint calls plus `Obj g_obj_across_units_after_define(...)`.

Dependencies/integration: works with the provider-definition TU and shared `tp.h`/`obj.h`.

Risks: same static lifetime ordering caveats.

Study notes: keeps the C++ test matrix symmetrical with the C matrix.

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/04-c-tp-provider.c`
Purpose: C TU that uses `TRACEPOINT_CREATE_PROBES` instead of `TRACEPOINT_DEFINE`, testing provider/probe creation timing relative to constructors and destructors.

Important symbols/configuration: helper-call constructors/destructors before provider creation, `#define TRACEPOINT_CREATE_PROBES` before including `tp.h`, and direct tracepoint calls after provider creation.

Dependencies/integration: another permutation in the constructor/destructor tracepoint-initialization test matrix.

Risks: probe creation timing is subtle; this file is specifically checking whether constructors/destructors can safely hit tracepoints around provider probe generation.

Study notes: unlike the `TRACEPOINT_DEFINE` cases, this one targets probe instantiation semantics directly.
