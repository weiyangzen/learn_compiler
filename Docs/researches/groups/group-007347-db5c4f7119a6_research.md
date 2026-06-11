## `sources/lttng-tools/tests/regression/ust/multi-lib/probes.h`
Purpose: parameterized UST tracepoint header for provider `multi`, used to generate many metadata-shape variants from one file via `ACTIVATE_PROBES_*` defines. It exercises field-name/type/order differences, enum declarations, float vs integer encodings, hex encodings, and “almost identical” probe layouts for comparator/regression coverage.
Study notes: depends on `lttng/tracepoint.h` and final inclusion of `lttng/tracepoint-event.h`; ABI-sensitive symbols are `TRACEPOINT_EVENT(multi, tp, ...)` and `TRACEPOINT_ENUM(multi, enum_a, ...)`. Main risk is intentional schema drift across variants: tests relying on exact metadata equality/order can break if field order, enum labels, or signedness change.

## `sources/lttng-tools/tests/regression/ust/multi-session/Makefile.am`
Purpose: automake glue for the `multi-session` regression script. It does not build binaries; it installs `test_multi_session` as `noinst_SCRIPTS` and copies it into out-of-tree build dirs.
Study notes: `all-local`/`clean-local` implement manual script mirroring, a repeated pattern across these test directories. Risk is low, but any new script must be added to both `noinst_SCRIPTS` and `EXTRA_DIST` or OOT builds will silently miss it.

## `sources/lttng-tools/tests/regression/ust/multi-session/ust_gen_nevents.h`
Purpose: defines four simple UST events (`tptest0`..`tptest3`) under provider `ust_gen_nevents` for multi-session testing. All four share the same `int`/`long` payload layout.
Study notes: important symbols are the four `TRACEPOINT_EVENT`s and the provider/include guards. Integration role is as a small test provider that yields predictable metadata and payloads; risk is minimal, mostly around maintaining the `TRACEPOINT_INCLUDE` placement outside the guard.

## `sources/lttng-tools/tests/regression/ust/namespaces/Makefile.am`
Purpose: packages `test_ns_contexts` and `test_ns_contexts_change` shell tests. Like sibling makefiles, it exists mainly to support `make dist` and OOT builds.
Study notes: no build logic beyond copying scripts. Risk is administrative: adding/removing namespace tests requires keeping both script lists aligned.

## `sources/lttng-tools/tests/regression/ust/nprocesses/Makefile.am`
Purpose: exposes the `test_nprocesses` regression script to automake. No binaries or libraries are built here.
Study notes: identical OOT copy/clean pattern as nearby directories. Integration is purely test harness distribution; failure mode is omitted script propagation.

## `sources/lttng-tools/tests/regression/ust/overlap/Makefile.am`
Purpose: top-level automake file for the `overlap` regression, with `SUBDIRS = demo` plus the top-level `test_overlap` script. It coordinates building the demo shared objects before the script runs.
Study notes: the split between `demo/` build artifacts and top-level script is the key integration point. Risk: `SUBDIRS` ordering matters because the script expects the demo artifacts to exist.

## `sources/lttng-tools/tests/regression/ust/overlap/demo/Makefile.am`
Purpose: builds the overlap demo program plus two noinst shared provider libraries when shared-library support is available. It explicitly forces libtool shared-module flags for otherwise static-only noinst libraries.
Study notes: key config is `NO_SHARED` gating, `FORCE_SHARED_LIB_OPTIONS`, and the separation between `liblttng-ust-provider-ust-tests-demo.la` and `...demo3.la`. This file is ABI/tooling-relevant because it controls dynamic-linking shape; risks are shared/static configuration drift and warning suppressions masking tracepoint-header issues.

## `sources/lttng-tools/tests/regression/ust/overlap/demo/demo.c`
Purpose: executable trace emitter that fires events from three providers (`ust_tests_demo`, `ust_tests_demo2`, `ust_tests_demo3`) after optional startup delay. It exercises dynamic probe overlap by combining direct provider inclusion with runtime-loaded provider libs.
Study notes: important configuration is `TRACEPOINT_DEFINE` plus `TRACEPOINT_PROBE_DYNAMIC_LINKAGE`; payload coverage includes integers, arrays, strings, network-endian ints, and floats through `ust_tests_demo2:loop`. Risk is that this file assumes the probe definitions and dynamic-linkage model remain compatible across all three headers.

## `sources/lttng-tools/tests/regression/ust/overlap/demo/tp.c`
Purpose: probe object generator for `ust_tests_demo.h`. It exists solely to emit the provider probe code with `TRACEPOINT_CREATE_PROBES`.
Study notes: integration role is build-time separation of declarations from generated probe objects. Risk is low; changing the included header changes the generated provider binary.

## `sources/lttng-tools/tests/regression/ust/overlap/demo/tp2.c`
Purpose: generated-probe translation unit for provider `ust_tests_demo2`. Same pattern as `tp.c`.
Study notes: required to materialize tracepoint definitions into the shared provider library. Risk is only mismatch with the header/provider name.

## `sources/lttng-tools/tests/regression/ust/overlap/demo/tp3.c`
Purpose: generated-probe translation unit for provider `ust_tests_demo3`. Same single-purpose probe emitter pattern.
Study notes: part of the shared library split that the overlap test is validating. Risk is limited to provider/header mismatch.

## `sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo.h`
Purpose: declares provider `ust_tests_demo` with `starting` and `done` events, both single-`int` payload events, plus loglevel and EMF model URI annotations. This tests metadata carrying loglevel and model URI annotations, not just payload fields.
Study notes: important symbols are `TRACEPOINT_LOGLEVEL` and `TRACEPOINT_MODEL_EMF_URI` attached to both events. Risk: model URI strings and loglevel metadata are part of expected metadata shape, so “cleanup” edits here can invalidate overlap/metadata tests.

## `sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo2.h`
Purpose: declares provider `ust_tests_demo2` with one rich `loop` event covering many CTF field encodings. It is the main payload-shape stressor in the overlap demo.
Study notes: notable fields include `ctf_integer_network`, `ctf_array`, `ctf_sequence`, `ctf_string`, and both float/double fields; loglevel is `TRACE_WARNING`. Risk is high sensitivity to field order and field-type encoding since this header is effectively metadata coverage.

## `sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo3.h`
Purpose: declares a minimal `done` event for provider `ust_tests_demo3`. It mainly exists to create a third provider/library combination in the overlap scenario.
Study notes: carries only a single integer field and a warning loglevel. Risk is minimal; its value is in provider separation, not payload complexity.

## `sources/lttng-tools/tests/regression/ust/periodical-metadata-flush/Makefile.am`
Purpose: distributes the `test_periodical_metadata_flush` regression script. No compiled artifacts are defined.
Study notes: identical OOT-copy structure to the other shell-test directories. Risk is only maintenance drift between `EXTRA_DIST` and the actual scripts.

## `sources/lttng-tools/tests/regression/ust/python-logging/test_python_logging.in`
Purpose: large shell regression harness for Python logging agent support, spanning enable/disable semantics, loglevel-only rules, filters, multi-session behavior, wildcard disable patterns, trigger notify action, and `LTTNG_UST_*_PATH` separator handling. It is the central behavioral test for Python event-rule plumbing.
Study notes: key dependencies are generated configure substitutions (`@PYTHON2_AGENT@`, `@RUN_PYTHON_AGENT_TEST@`), `utils.sh` helpers, the `gen-py-events.py` test app, and many lttng CLI wrapper functions. Risks: heavy mutable global state (`TRACE_PATH`, `tracee_pids`), `mktemp -u` race potential, and broad coupling to exact CLI/output semantics.

## `sources/lttng-tools/tests/regression/ust/rotation-destroy-flush/Makefile.am`
Purpose: packages the `test_rotation_destroy_flush` script. It is distribution/build-dir plumbing only.
Study notes: same copy/remove pattern as other regression shell tests. Risk is low and operational.

## `sources/lttng-tools/tests/regression/ust/stall-buffer/Makefile.am`
Purpose: ships the Python-based stall-buffer regression suite and helpers. It treats the Python files as scripts to be mirrored into OOT builds.
Study notes: the important configuration is the full helper/test list in both `noinst_SCRIPTS` and `EXTRA_DIST`. Any new helper omitted here would break OOT execution.

## `sources/lttng-tools/tests/regression/ust/stall-buffer/common.py`
Purpose: shared support for stall-buffer tests: scenario description, GDB script generation, traced app lifecycle, trace statistics extraction with `bt2`, and trace dumping. `StallScenario` is the main abstraction, encoding producer scheduling and expected counters.
Study notes: dependencies are `bt2`, `gdb_helper.py`, `subprocess`, and in-tree `lttngtest` application/session helpers. Risks are strong coupling to internal message classes like `bt2._EventMessageConst` and to GDB-driven SIGKILL semantics; both are brittle if libraries or helper behavior change.

## `sources/lttng-tools/tests/regression/ust/stall-buffer/gdb_helper.py`
Purpose: GDB-side Python helpers used by stall-buffer tests to discover LTTng testpoint symbols in loaded binaries and place breakpoints on all matching variants. It bridges symbol-level testpoints to runtime inferior control.
Study notes: key functions are `list_testpoints`, `get_testpoints`, `install_breakpoint_commands`, and `break_testpoint`; symbol discovery shells out to `nm | grep`. Risks: shell command parsing is Unix-tool dependent, and testpoint caching by PID can go stale if objfiles change after attach.

## `sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_complex.py`
Purpose: brute-force long regression over 3-producer Cartesian products of ring-buffer testpoints, validating that session destruction and final trace consumption do not hang under complex stalled-buffer states. It tests both discard and overwrite record-loss modes in parallel via `multiprocessing`.
Study notes: important symbols are `all_testpoints`, `run_test`, `Result`, and the long-test gate `lttngtest._Environment.run_long_regression_tests()`. Risks are high runtime/resource cost, asynchronous callback complexity, and the assumption that “impossible” scenarios manifest as `TimeoutExpired`.

## `sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_simple.py`
Purpose: targeted stalled-buffer scenarios with explicit expectations for events, discarded events, packets, and discarded packets. It validates specific fast-path and slow-path ring-buffer crash points against trace statistics.
Study notes: `run_simple_scenario`, `fast_path_scenarios`, and `slow_path_scenarios` encode the behavioral spec, with one multi-producer schedule included for a high-throughput corner case. Risk is that expectations are tightly tied to current ring-buffer internals; internal algorithm changes can require mass expectation updates.

## `sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_slow.py`
Purpose: verifies that `ust_app_release()` is not called merely because a traced app is slow to respond; it must happen only after the app/socket actually dies. It uses dual GDB attachments, FIFOs, and marker files to observe both sessiond and the app.
Study notes: important configuration constants are `REGISTER_TIMEOUT`, `STALL_SECONDS`, `STALL_HIT_TIMEOUT`, and `APP_GDB_HOLD_SECONDS`; it also relies on private helpers like `test_env._sessiond` and `app._process`. Main risks are fragility from private attribute use and the post-kill polling loop lacking a hard upper timeout.

## `sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_timer.py`
Purpose: validates that the stall watchdog timer can repair stalled buffers without needing session destruction, contrasting enabled vs disabled watchdog behavior. With watchdog disabled, the test intentionally expects trace-stat mismatch until a forced stop.
Study notes: the critical branch is `disable_watchdog`, which changes channel creation and whether the test waits for `session.rotate(wait=True)` or forces `session.stop()`. Risk: timing assumptions (`10 * watchdog period`) can become flaky on slow systems.

## `sources/lttng-tools/tests/regression/ust/test_no_event_timestamps.py`
Purpose: checks that empty UST packet headers still produce meaningful begin/end timestamps, allowing inference that no events occurred during the interval. It also validates there were zero received/discarded events.
Study notes: it reads raw stream files directly at hard-coded offsets 32 and 40 for 8-byte timestamps, gated to `x86_64` 64-bit systems. Main risk is ABI sensitivity: packet-header layout or trace-format changes would invalidate the fixed offsets.

## `sources/lttng-tools/tests/regression/ust/type-declarations/Makefile.am`
Purpose: builds the `type-declarations` test program and ships the Python validator. It adds `UST_CFLAGS`, `UST_LIBS`, `DL_LIBS`, and disables redundant-decls warnings for tracepoint headers.
Study notes: this is both build config and test packaging. Risk lies in keeping the program name/path aligned with `test_type_declarations.py`.

## `sources/lttng-tools/tests/regression/ust/type-declarations/test_type_declarations.py`
Purpose: runs `type-declarations`, captures five emitted events, and validates enum field textual mappings via `bt2`. It specifically checks global enum type declarations and auto-incremented enum values.
Study notes: dependencies are `lttngtest`, `bt2`, and the compiled app; it expects event order to be stable (`events[0]`, `events[1]`, etc.). Risk: this is order-sensitive and assumes Babeltrace stringification preserves label formatting like `"(zero)"`.

## `sources/lttng-tools/tests/regression/ust/type-declarations/type-declarations.c`
Purpose: tiny emitter for enum-type-declaration testing. It fires two iterations of `tptest` and `tptest_bis`, then one `test_auto`, for an expected total of five events.
Study notes: `TRACEPOINT_DEFINE` and `TRACEPOINT_CREATE_PROBES` are both set in one TU, so this binary owns the provider definitions. Risk is minimal; changes mostly affect emitted sequence/order relied on by the Python test.

## `sources/lttng-tools/tests/regression/ust/type-declarations/ust_tests_td.h`
Purpose: provider `ust_tests_td` metadata definition for global enums and events using them. It covers repeated enum type reuse, multiple integral storage types, ranges, and `ctf_enum_auto` behavior.
Study notes: important symbols are `TRACEPOINT_ENUM(testenum/testenum2/testenum3)` and events `tptest`, `tptest_bis`, `test_auto`. Risk is metadata-centric: even small label/value edits will cascade into the validator’s expected textual mappings.

## `sources/lttng-tools/tests/regression/ust/ust-app-ctl-paths/Makefile.am`
Purpose: distributes three shell tests for UST app/control path behavior. No compiled targets are declared.
Study notes: same standard script-copy implementation. Risk is purely maintenance.

## `sources/lttng-tools/tests/regression/ust/ust-constructor/Makefile.am`
Purpose: packages the constructor/destructor coverage Python tests and common helper module. It treats the directory as a Python test package by copying `__init__.py`.
Study notes: test coverage is split by C/C++ and static/shared linkage. Risk is only OOT packaging drift.

## `sources/lttng-tools/tests/regression/ust/ust-constructor/__init__.py`
Purpose: package marker for Python imports in the `ust-constructor` directory. No runtime logic is present.
Study notes: its main integration role is making local module imports predictable under copied build-dir execution. Risk is negligible.

## `sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_c_dynamic.py`
Purpose: validates C constructor/destructor tracepoint coverage for a dynamically linked test object. It combines common expected events with shared-object-specific expectations and skips if the app is absent under `NO_SHARED`.
Study notes: depends entirely on `ust_constructor_common.capture_trace()` and `validate_trace()`. Risk is expectation drift if the underlying test app changes constructor order or if shared builds are disabled.

## `sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_c_static.py`
Purpose: same coverage idea as the dynamic test, but for the static-archive variant. It does not skip on missing binary, so build availability is treated as mandatory.
Study notes: important configuration is the application path and the `expected_events_common + expected_events_tp_a` set. Risk is strict event-order/content dependence delegated to the common validator.

## `sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_cpp_dynamic.py`
Purpose: C++ constructor/destructor coverage test for the shared-object variant. It layers common C, common C++, and shared-object-specific expected events.
Study notes: same capture/validate flow as the other constructor tests; some expected events may be skipped later based on heap compound-literal detection. Risk is extra sensitivity to C++ static initialization order.

## `sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_cpp_static.py`
Purpose: C++ constructor/destructor coverage test for the static archive variant. It includes both common and archive-specific C/C++ expectations.
Study notes: no skip-on-missing-binary, so it assumes the static variant is always built. Risk is again initialization/destruction ordering and compiler/runtime differences.

## `sources/lttng-tools/tests/regression/ust/ust-constructor/ust_constructor_common.py`
Purpose: shared trace capture and validation framework plus the full expected-event catalogs for constructor/destructor tests. It also probes `uses_heap` at import time to mark some C/C++ events as `may_fail`.
Study notes: key functions are `capture_trace()` and `validate_trace()`; key data are `expected_events_*` arrays with per-event `name`, `msg`, `count`, and optional `may_fail`. Risks: import-time subprocess execution is side-effectful, and `validate_trace()` mutates the passed expectations in place.

## `sources/lttng-tools/tests/regression/ust/ust-dl/Makefile.am`
Purpose: builds a dynamic-loading regression environment: `prog`, three shared libraries (`libfoo`, `libbar`, `libzzz`), a tracepoint provider library (`libtp`), and stripped `.so` copies with external debug info plus GNU debuglinks. It is explicitly shared-library and binary-tooling oriented.
Study notes: notable config is `NO_SHARED` gating, `objcopy` rules extracting `.debug` files, and the manual copy of `.libs/*.so` into builddir-visible names. Risks are platform/toolchain dependence around `objcopy`, `dlmopen`, and libtool shared-module behavior.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libbar-tp.c`
Purpose: probe-definition TU for `libbar` tracepoints. It materializes `TRACEPOINT_CREATE_PROBES` for `libbar-tp.h`.
Study notes: integration is with the separate `libtp` provider library rather than `libbar` itself. Risk is limited to provider/header mismatch.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libbar-tp.h`
Purpose: declares provider `libbar` with a single empty-payload `bar` event. It provides the tracepoint ABI consumed by `libbar.c`.
Study notes: the provider name and include path are the important configuration. Risk is low; its value is in dynamic library load/unload coverage rather than payload semantics.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libbar.c`
Purpose: exports `bar()` and emits `tracepoint(libbar, bar)` using dynamic-linkage probe mode. This is a leaf in the test library chain aside from its dependency on `libzzz`.
Study notes: key defines are `TRACEPOINT_DEFINE` and `TRACEPOINT_PROBE_DYNAMIC_LINKAGE`; function `bar()` returns `1` after emitting. Risk is linkage/model specific: moving probe mode or provider ownership would alter the dl test.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libbar.h`
Purpose: export header for `bar()`. It marks the symbol with `LTTNG_EXPORT`.
Study notes: tiny but ABI-relevant because the exported symbol is resolved via linked dependencies in the dlopen test. Risk is negligible.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libfoo-tp.c`
Purpose: probe-definition TU for `libfoo`. Same generated-probes pattern as the other `*-tp.c` files.
Study notes: compiled into `libtp.la`, not into `libfoo` directly. Risk is low.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libfoo-tp.h`
Purpose: declares provider `libfoo` with one empty `foo` event. It is the metadata side of `libfoo.c`.
Study notes: simplest possible event shape, chosen so the dl test focuses on load/unload instrumentation rather than payload decoding. Risk is minimal.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libfoo.c`
Purpose: exports `foo()`, emits `libfoo:foo`, then calls `bar()`. This makes `libfoo` the top of the dependency chain `foo -> bar -> zzz`.
Study notes: important integration is both direct event emission and indirect library dependency traversal. Risk is that changing the call graph changes expected library load behavior in the test.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libfoo.h`
Purpose: export header for `foo()`. It is part of the ABI surface used by `prog.c` through `dlsym`.
Study notes: only symbol is `LTTNG_EXPORT int foo(void);`. Risk is low but renaming breaks the test’s explicit `dlsym("foo")`.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libzzz-tp.c`
Purpose: probe-definition TU for `libzzz`. Same single-purpose generated code file.
Study notes: part of the provider library used alongside dynamically loaded libs. Risk is negligible.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libzzz-tp.h`
Purpose: declares provider `libzzz` with one empty `zzz` event. It supports tracing on the deepest dependency library.
Study notes: payload-free, provider-focused definition. Risk is low.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libzzz.c`
Purpose: exports `zzz()` and emits `libzzz:zzz` using dynamic-linkage probes. It is the bottom dependency in the load/unload chain.
Study notes: the file mirrors `libbar.c`/`libfoo.c` structurally. Risk is only around tracepoint provider ownership/linkage.

## `sources/lttng-tools/tests/regression/ust/ust-dl/libzzz.h`
Purpose: declaration header for `zzz()`. Unlike `foo`/`bar`, it does not use `LTTNG_EXPORT`.
Study notes: that difference may reflect local-only linkage expectations in the test setup. Risk is small, but export visibility changes could alter loader behavior across platforms.

## `sources/lttng-tools/tests/regression/ust/ust-dl/prog.c`
Purpose: dynamic-loader driver that mixes `dlopen`, optional `dlmopen`, repeated opens, symbol lookup, one `foo()` call, and balanced `dlclose()` calls. It is designed to trigger both user-space tracing hooks and library load/unload metadata events.
Study notes: key dependencies are `libfoo.so`, `libbar.so`, `libzzz.so`, `dlsym`, and `dlerror`; build config provides `_GNU_SOURCE` and `HAVE_DLMOPEN`. Risk: behavior is libc/platform dependent, especially around namespace loading and duplicate opens.

## `sources/lttng-tools/tests/regression/ust/ust-dl/test_ust-dl.py`
Purpose: integration test for `liblttng-ust-dl.so` preload instrumentation. It verifies expected `lttng_ust_dl:*` and `lttng_ust_lib:*` events and that each test library loads exactly once.
Study notes: important configuration is `LD_PRELOAD=...liblttng-ust-dl.so` and `LD_LIBRARY_PATH` pointing at the builddir test libs; `have_dlmopen` is detected via `ctypes`. Risks: event counts are only lower-bounded, not exact, and the test depends on loader semantics and path names remaining stable.

## `sources/lttng-tools/tests/stress/Makefile.am`
Purpose: distributes stress shell scripts for multi-session/multi-app scenarios. No build logic beyond script copying is present.
Study notes: includes `launch_ust_app` plus two stress scripts. Risk is only packaging consistency.

## `sources/lttng-tools/tests/template_test.py`
Purpose: template for new Python TAP-based tests using `lttngtest` and `bt2`. It demonstrates session creation, event rule setup, app launch, trace validation, and platform-requirement gating.
Study notes: this is documentation-as-code; the import path comment is intentionally placeholder and must be edited when copied. Risk is that users may copy it without fixing `parents[...]` or `has_platform_requirements`.

## `sources/lttng-tools/tests/unit/Makefile.am`
Purpose: central unit-test build matrix for C/C++ and optional Python `liblttngctl` tests. It defines test binaries, links against internal libraries, generates Python bindings with `clang2py` when available, and copies support scripts for OOT builds.
Study notes: important configuration includes `include $(top_srcdir)/aminclude_static.am`, `LOG_DRIVER`, conditional `HAVE_LIBLTTNG_UST_CTL` / `HAVE_CLANG2PY`, and many per-test `*_LDADD` settings. Risk is high coupling to internal library partitioning and generated binding availability.

## `sources/lttng-tools/tests/unit/ini_config/Makefile.am`
Purpose: builds the `ini_config` unit test and distributes `sample.ini` plus the shell wrapper entry in `EXTRA_DIST`. It links against TAP and `libcommon-gpl`.
Study notes: simple unit-test makefile, but it depends on static include conventions from `aminclude_static.am`. Risk is low.

## `sources/lttng-tools/tests/unit/ini_config/ini_config.cpp`
Purpose: unit test for INI parsing through `config_get_section_entries()`. It checks global-section handling, section filtering, numeric/text entry parsing, and expanded-path handling.
Study notes: key symbols are `entry_handler`, local `state`, and the global logging option variables required by common code. Risk is modest: it casts the callback type and assumes path expansion plus section names with spaces behave identically across platforms.

## `sources/lttng-tools/tests/unit/ini_config/sample.ini`
Purpose: fixture INI file for the parser unit test. It covers a global entry, simple sections, indentation, and a section/name containing spaces.
Study notes: the exact values `42` and `another value` are asserted in the test. Risk is only fixture drift against hard-coded expectations.

## `sources/lttng-tools/tests/unit/liblttngctl/common.py`
Purpose: tiny helper module for ctypes-based `liblttngctl` tests. It imports the generated `lttng` Python bindings and provides `get_channel_instance()` for creating channels with default UST/per-UID domain settings.
Study notes: integration depends on `tests/unit/liblttngctl/lttngctl/lttng.py` having been generated. Risk is low, but failures here cascade across many Python unit tests.

## `sources/lttng-tools/tests/unit/liblttngctl/test_automatic_memory_reclamation_policy.py`
Purpose: exercises getter/setter validation for channel automatic memory reclamation policy, both on mock channel objects and through a live sessiond-backed channel listing. It focuses on null handling, missing extended attributes, unset values, and simple integration.
Study notes: key dependencies are generated `lttng` ctypes bindings, `common.get_channel_instance()`, and `LTTNG_RUNDIR` pointing at the test environment. Risk: the integration half assumes a single channel and directly uses returned channel arrays without extra filtering.

## `sources/lttng-tools/tests/unit/liblttngctl/test_preallocation_policy.py`
Purpose: similar ctypes unit coverage for channel preallocation policy. It adds one invalid-value test and checks the default sessiond-backed policy is `PREALLOCATE`.
Study notes: important symbols are `lttng_channel_(get|set)_preallocation_policy` and the live-session enumeration path. Risk: same single-channel assumption as sibling tests, plus reliance on current default policy semantics.

## `sources/lttng-tools/tests/unit/liblttngctl/test_reclaim_channel_memory.py`
Purpose: broad API validation for `lttng_reclaim_channel_memory` and its async handle API. It covers bad arguments, missing sessiond, unsupported/nonexistent targets, a live success path, and handle inspection/wait helpers.
Study notes: this is more integration-heavy than other ctypes tests because it creates a real session/channel first and reuses their names across cases. Risk: some assertions accept multiple statuses, reflecting behavior variability; that makes regressions subtler to interpret.

## `sources/lttng-tools/tests/unit/liblttngctl/test_session_trace_format.py`
Purpose: tests session trace-format APIs: descriptor setter validation, session creation with explicit formats, and querying created sessions for their stored format. It covers default, CTF 1.8, and CTF 2.
Study notes: dependencies are the generated ctypes bindings and manual `free()` from libc for `lttng_list_sessions()` results. Risks: the test assumes `session_list[0]` is the newly created session and does not isolate by name, which can misbehave if other sessions exist.

## `sources/lttng-tools/tests/unit/liblttngctl/test_stream_info.py`
Purpose: exhaustive ctypes test matrix for data-stream info retrieval APIs across per-UID/per-PID sharing and per-CPU/per-channel allocation policies. It validates set/list accessors, UID/PID/bitness/cpu-id getters, and memory-usage queries.
Study notes: key helpers are `get_sets`, `get_set_ptr`, and `get_stream_info`; globals `current_buffer_sharing_policy` and `current_buffer_allocation_policy` drive expected status semantics. Risks: large combinatorial runtime, strong assumptions that index `0` exists/is representative, and dependence on a live app staying around so streams remain allocated.

## `sources/lttng-tools/tests/unit/liblttngctl/test_watchdog_timer.py`
Purpose: ctypes unit coverage for channel watchdog timer interval getters/setters, including null handling, absent extended attributes, mock set/get, and a simple live-session validation of the default interval. It tests both pure API and sessiond integration behavior.
Study notes: the integration path enumerates session domains/channels similarly to sibling tests. Risk: `test_get_watchdog_timer_no_timer_set()` appears to assign `lttng.type` instead of `domain_instance.type`, which makes that setup suspicious and worth double-checking.

## `sources/lttng-tools/tests/unit/test_action.cpp`
Purpose: C++ unit test for the action API family: notify, list, rotate-session, start-session, stop-session, and snapshot-session. It validates type identity, default/custom rate policies, session-name setters/getters, list iteration, and serialize/deserialize equality.
Study notes: important dependencies are internal action headers, payload/payload-view support, and TAP; the C++ range adapters `lttng::ctl::const_action_list_view` and `action_list_view` are notable integration points. Risk is mainly around serialization format evolution and default-policy assumptions (`every_n=1`).

## `sources/lttng-tools/tests/unit/test_buffer_view.cpp`
Purpose: focused unit test for `lttng_buffer_view_contains_string()`. It checks null-terminated string containment behavior at exact, too-short, and too-long lengths.
Study notes: simple fixture buffer `"Allo\0"` and two views drive all assertions. Risk is minimal; this is a precise contract test.

## `sources/lttng-tools/tests/unit/test_condition.cpp`
Purpose: unit test for `lttng_condition_event_rule_matches` around a user-tracepoint event rule with pattern, filter, exclusions, and a log-level rule. It validates that the condition references the original rule and survives serialization/deserialization.
Study notes: critical symbols are `lttng_event_rule_user_tracepoint_*`, `lttng_log_level_rule_at_least_as_severe_as_create()`, and `lttng_condition_serialize()`. Risk is that equality semantics must remain stable across internal rule serialization changes.

## `sources/lttng-tools/tests/unit/test_directory_handle.cpp`
Purpose: unit test for recursive subdirectory removal behavior under `FAIL_NON_EMPTY` and `SKIP_NON_EMPTY` flags. It builds a nested tree plus a file, then verifies both failure/skip behavior and successful cleanup after file removal.
Study notes: important helpers are `create_non_empty_hierarchy_with_root()`, `remove_file_from_hierarchy()`, and `lttng_directory_handle_remove_subdirectory_recursive()`. Risks are filesystem/permission dependence on `/tmp` semantics and the test’s reliance on `errno == ENOENT` after `stat()` failures.
