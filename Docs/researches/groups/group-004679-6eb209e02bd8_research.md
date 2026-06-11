## `sources/bpf-next/tools/tracing/rtla/src/timerlat_hist.c`
- Purpose: implements `rtla timerlat hist`, collecting per-CPU timer-latency histograms for IRQ, kernel-thread, and optional user-thread contexts, then printing bucketed data plus summaries.
- Important symbols/config: `timerlat_hist_cpu` stores per-context bucket arrays and min/sum/max/counts; `timerlat_hist_data` stores histogram sizing; `timerlat_hist_parse_args()` defines CLI knobs like `--bucket-size`, `--entries`, `--no-irq`, `--no-summary`, `--with-zeros`, `--bpf-action`, and switches default mode from `TRACING_MODE_BPF` to `TRACING_MODE_MIXED` when auto-analysis or trace output is needed.
- Dependencies/integration: consumes `timerlat.h`, `timerlat_aa.h`, `timerlat_bpf.h`, `common.h`; registers a `ftrace:timerlat` handler via `tep_register_event_handler`; in BPF mode it pulls histogram/summary state via `timerlat_bpf_get_hist_value()` and `timerlat_bpf_get_summary_value()`, and uses common helpers like `common_threshold_handler()`, `should_continue_tracing()`, `osnoise_report_missed_events()`.
- Risks/study notes: histogram arrays are indexed by global `nr_cpus` and assume CPU IDs are valid/offline-safe; summary/header skip logic only checks IRQ/thread counts, so user-only workloads can be hidden if those counts stay zero; `no-index` without `with-zeros` is rejected because zero-row suppression would make output ambiguous; useful entry points for behavior are `timerlat_hist_update()`, `timerlat_hist_bpf_pull_data()`, and `timerlat_print_stats()`.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_top.c`
- Purpose: implements `rtla timerlat top`, a live per-CPU summary view showing current/min/avg/max timer latency for IRQ/thread/user contexts instead of histogram buckets.
- Important symbols/config: `timerlat_top_cpu` tracks `cur_*`, `min_*`, `sum_*`, `max_*`, and counts; `timerlat_top_parse_args()` adds `--quiet` and `--aa-only` in addition to shared timerlat options, defaults to BPF mode, and enables pretty ANSI output on TTYs unless quiet.
- Dependencies/integration: same timerlat/common stack as histogram mode; tracefs mode uses `top_main_loop(tool)`, BPF mode uses `timerlat_top_bpf_main_loop()` and `timerlat_top_bpf_pull_data()` against timerlat BPF summary maps (`SUMMARY_CURRENT`, `COUNT`, `MIN`, `MAX`, `SUM`); output goes through `trace_seq`.
- Risks/study notes: display suppression also keys off IRQ/thread counts, so user-only data may not print; `aa_only` bypasses event parsing and only waits for stop conditions, so research into threshold behavior should include `common_threshold_handler()` and analyzer code outside this file; `timerlat_top_print_sum()` compresses total count into mantissa/exponent form (`ALL #... eN`), which is presentation logic, not raw data.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_u.c`
- Purpose: launches one user-space workload process per monitored CPU for timerlat “user threads” mode, pins and prioritizes each child, then drives tracing by blocking on per-CPU `timerlat_fd`.
- Important symbols/config: `timerlat_u_main()` sets CPU affinity, scheduler (`SCHED_FIFO` priority 95 by default or `sched_attr` override), optional cgroup membership, then opens `osnoise/per_cpu/cpu%d/timerlat_fd` from tracefs and loops on `read()`; `timerlat_u_dispatcher()` forks children and supervises them until `should_run` clears or all children exit.
- Dependencies/integration: relies on globals/helpers from `common.h` and `utils` such as `nr_cpus`, `__set_sched_attr()`, `set_pid_cgroup()`, `debug_msg()`, `fatal()`; called by higher-level timerlat orchestration through the header interface.
- Risks/study notes: supervisor polling is coarse (`sleep(1)`), shutdown is hard kill via `SIGKILL`, and `waitpid(-1, ..., WNOHANG)` handling treats any nonzero return as “a child changed” without distinguishing `-1`; the cgroup error path in `timerlat_u_main()` exits the pthread/process oddly via `pthread_exit()` after fork, worth reviewing if used heavily.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_u.h`
- Purpose: declares the user-workload control block shared between timerlat core and the user-thread dispatcher.
- Important symbols/config: `struct timerlat_u_params` carries lifecycle flags (`should_run`, `stopped_running`), CPU mask (`cpu_set_t *set`), cgroup target, and optional `struct sched_attr *sched_param`; `timerlat_u_dispatcher(void *data)` is the exported thread entry point.
- Dependencies/integration: depends on `cpu_set_t` and `struct sched_attr` definitions from included system/common headers elsewhere; intended as the bridge between timerlat option parsing and `timerlat_u.c`.
- Risks/study notes: fields are plain ints/pointers with no synchronization primitives, so callers must coordinate visibility/thread safety externally.

## `sources/bpf-next/tools/tracing/rtla/src/trace.c`
- Purpose: wraps tracefs/TEP instance lifecycle, trace saving, event registration, filter/trigger management, and missed-event accounting for rtla tools.
- Important symbols/config: instance management via `trace_instance_init/start/stop/destroy`; event list management via `trace_event_alloc()`, `trace_event_add_filter()`, `trace_event_add_trigger()`, `trace_events_enable()/disable()/destroy()`; `save_trace_to_file()` copies the trace file to userspace output; hist triggers get special post-stop capture through `trace_event_save_hist()`.
- Dependencies/integration: built on `tracefs` and `libtraceevent` (`tep_*`, `trace_seq`); `collect_registered_events()` calls per-event handlers previously installed by tools like timerlat hist/top; uses `utils.h` helpers for logging, allocation, prefixes, and path sizing.
- Risks/study notes: filter/trigger enablement is all-or-fail and does not roll back already-enabled earlier events; `collect_registered_events()` ignores handler return values; hist saving assumes trigger strings beginning with `"hist:"` and writes `<system>_<event>_hist.txt` in CWD.

## `sources/bpf-next/tools/tracing/rtla/src/trace.h`
- Purpose: exposes trace-instance and event-list APIs to rtla components.
- Important symbols/config: `struct trace_events` stores linked-list event specs plus optional filter/trigger text and enable flags; `struct trace_instance` owns tracefs instance, local TEP handle, `trace_seq`, and counters for `missed_events`/`processed_events`.
- Dependencies/integration: consumers include timerlat and likely other rtla tools; functions cover tracer enable/disable, instance lifecycle, trace persistence, event enable/disable, and buffer sizing.
- Risks/study notes: `get_trace_seq()` is declared here but not defined in the visible subset, so its implementation must exist elsewhere; callers depend on correct pairing of `trace_events_enable()` and `trace_events_destroy()` to avoid stale filters/triggers.

## `sources/bpf-next/tools/tracing/rtla/src/utils.c`
- Purpose: shared utility layer for logging, parsing, scheduler setup, procfs/cgroup manipulation, CPU affinity management, DMA latency tuning, and optional cpuidle state control.
- Important symbols/config: parsers include `get_llong_from_str()`, `parse_cpu_set()`, `parse_stack_format()`, `parse_seconds_duration()`, `parse_ns_duration()`, `parse_prio()`, `parse_optional_arg()`, `strtoi()`; runtime helpers include `__set_sched_attr()`, `set_comm_sched_attr()`, `set_pid_cgroup()`, `set_comm_cgroup()`, `auto_house_keeping()`, `set_cpu_dma_latency()`; optional libcpupower block saves/restores idle-state disable flags per CPU.
- Dependencies/integration: depends on Linux `/proc`, cgroup v2 mount layout, scheduler syscalls, and optional `libcpupower`; widely used by timerlat argument parsing and workload setup.
- Risks/study notes: many helpers return simple 0/1 or `-1` without rich diagnostics; procfs scanning only checks process `comm`, not thread names under `/proc/<pid>/task`; `parse_ns_duration()` accepts colon-delimited suffixes to support SCHED_DEADLINE specs; cgroup helpers assume writable `cgroup.procs` under cgroup v2 only.

## `sources/bpf-next/tools/tracing/rtla/src/utils.h`
- Purpose: declares shared constants, inline helpers, scheduler structures, and utility APIs used across rtla source files.
- Important symbols/config: path and numeric macros (`MAX_PATH`, `MAX_NICE`, `MIN_NICE`, `BUFF_U64_STR_SIZE`), prefix helpers (`str_has_prefix`, `container_of`), aggregation helpers (`update_min/max/sum`), fallback definition of `struct sched_attr`, `enum stack_format`, and result enum (`PASSED`, `ERROR`, `FAILED`).
- Dependencies/integration: forms the ABI between rtla modules and `utils.c`; also provides compile-time libcpupower stubs when `HAVE_LIBCPUPOWER_SUPPORT` is absent.
- Risks/study notes: `container_of` uses GNU `typeof`; inline `update_sum()` assumes caller manages overflow; result enum’s `FAILED` differs from standard `EXIT_FAILURE`, so code must not conflate semantic “threshold hit” with generic process failure.

## `sources/bpf-next/tools/tracing/rtla/tests/bpf/bpf_action_map.c`
- Purpose: minimal BPF test program for rtla BPF-action plumbing; it writes a sentinel value into a map when the `timerlat_action` tracepoint/program hook fires.
- Important symbols/config: defines `rtla_test_map` as a one-entry `BPF_MAP_TYPE_ARRAY` keyed by `unsigned int` with `unsigned long long` value; `action_handler()` stores `42` at key `0`.
- Dependencies/integration: uses kernel/libbpf section annotations (`SEC("license")`, `SEC(".maps")`, `SEC("tp/timerlat_action")`) and depends on a tracepoint context type `struct trace_event_raw_timerlat_sample` declared elsewhere.
- Risks/study notes: test validates “action executed” but not argument contents; there is no bounds/error handling beyond libbpf helper return conventions.

## `sources/bpf-next/tools/tracing/rtla/tests/engine.sh`
- Purpose: common shell harness for rtla tests, with TAP-like output, osnoise state reset, command execution, timeout control, and output matching.
- Important symbols/config: `test_begin()/test_end()` manage counting and rerun with `TEST_COUNT`; `reset_osnoise()` restores tracefs `osnoise` defaults and removes dangling instances; `check()` runs a command, captures combined output, checks exit code plus expected/unexpected regexes; `check_with_osnoise_options()` pre-seeds tracefs options to test whether rtla resets them.
- Dependencies/integration: assumes writable `/sys/kernel/tracing`, presence of `stdbuf`, `timeout`, `col`, Bash, and an `rtla` binary in `RTLA` or `./rtla`; intended for sourced use by individual test scripts.
- Risks/study notes: heavy reliance on `eval` means argument quoting matters; `reset_osnoise()` hardcodes instance names and osnoise defaults copied from kernel code, so kernel-side changes can desynchronize tests.

## `sources/bpf-next/tools/tracing/rtla/tests/scripts/check-priority.sh`
- Purpose: helper script that asserts processes matching a name prefix have the expected scheduler policy/priority output from `chrt -p`.
- Important symbols/config: `pgrep ^$1` locates PIDs, then each PID is checked by parsing the first and last colon-separated lines of `chrt -p`; success prints `Priorities are set correctly`.
- Dependencies/integration: depends on `pgrep`, `chrt`, `cut`, `head`, `tail`, `grep`; likely used from higher-level rtla tests verifying priority propagation.
- Risks/study notes: process-name matching is regex-based and unquoted; repeated `chrt -p` invocation per PID is inefficient but acceptable for test usage.

## `sources/bpf-next/tools/tracing/rtla/tests/unit/unit_tests.c`
- Purpose: Check-based unit tests for core `utils` parsing helpers.
- Important symbols/config: tests cover `strtoi()`, `parse_cpu_set()`, and `parse_prio()`; `nr_cpus` is defined in-test and set to `8` so `parse_cpu_set()` can validate bounds without full rtla runtime.
- Dependencies/integration: links directly against `../../src/utils.h` and expects corresponding implementation at build time; uses `check.h` test macros and runner API.
- Risks/study notes: coverage is narrow relative to `utils.c`; tests do not exercise cgroup, DMA latency, deadline-unit error branches beyond one `d:10ms:100ms` happy path and one invalid period ordering.

## `sources/bpf-next/tools/unittests/kdoc-test-schema.yaml`
- Purpose: YAML/JSON-schema-style definition for kernel-doc dynamic test files.
- Important symbols/config: top-level `tests` is an array with required `name`, `fname`, and `expected`; each expected item may include `kdoc_item`, `rst`, and `man`; `kdoc_item` models parser output fields such as `name`, `type`, line numbers, sections, parameters, and `other_stuff`.
- Dependencies/integration: consumed by Python schema-validation tests and by humans authoring `kdoc-test.yaml`; schema target is draft-07 JSON Schema.
- Risks/study notes: the file uses YAML syntax and a simplified schema shape; `tests` uses `properties` where JSON Schema would usually expect `items` for array elements, so validation behavior depends on `jsonschema` interpreting this structure as authored.

## `sources/bpf-next/tools/unittests/kdoc-test.yaml`
- Purpose: canonical test corpus for kernel-doc parser/output behavior, including functions, variables, structs, tables, ASCII-art, exports, and annotation-heavy signatures.
- Important symbols/config: each entry supplies `source` plus expected parser items and/or man/rst output; later cases exercise transforms for annotations like `__guarded_by`, `LIST_HEAD`, `__cond_acquires`, and struct/variable formatting edge cases.
- Dependencies/integration: loaded dynamically by `test_kdoc_parser.py` and validated by `test_kdoc_test_schema.py`; also indirectly tests transform rules used by kernel-doc Python code in `tools/lib/python/kdoc`.
- Risks/study notes: many expected `man` outputs normalize timestamps/months, so output generators must be date-insensitive or tests must scrub dates; the corpus includes known oddities like struct-group regex limitations and lock annotation stripping, making it a good map of supported parser heuristics rather than formal C semantics.

## `sources/bpf-next/tools/unittests/run.py`
- Purpose: simple Python unittest discovery entry point for the `tools/unittests` tree.
- Important symbols/config: computes `TOOLS_DIR`, prepends it to `sys.path`, discovers `test*.py` under `tools/unittests`, then runs the suite via `TestUnits().run("", suite=suite)`.
- Dependencies/integration: depends on `lib.python.unittest_helper.TestUnits`; meant to be the top-level local runner for these Python unit tests.
- Risks/study notes: no argument parsing or filtering here; all customization must come from `TestUnits` or environment.

## `sources/bpf-next/tools/unittests/test_cmatch.py`
- Purpose: unit tests for `kdoc.c_lex.CMatch` macro-search/substitution behavior and for transform patterns used by kernel-doc.
- Important symbols/config: `TestSearch` validates extraction of annotation macros; `TestSubSimple` and `TestSubMultipleMacros` validate backreference substitution semantics, whitespace cleanup, and failure modes for greedy placeholders; `TestSubWithLocalXforms` mirrors subsets of `xforms_lists.py` for struct/function/var transforms like `struct_group`, `DECLARE_BITMAP`, `LIST_HEAD`, and lock annotations.
- Dependencies/integration: imports `CMatch`, `KernRe`, and `run_unittest`; acts as a focused behavioral contract for regex-driven source normalization before kernel-doc parsing.
- Risks/study notes: the file contains a duplicated `TestCaseDiff` class and a duplicated `test_struct_kcov` method name, so the earlier definition is overwritten by the later one; one unused import (`KernRe`) suggests either future expansion or stale test scaffolding.

## `sources/bpf-next/tools/unittests/test_kdoc_parser.py`
- Purpose: comprehensive dynamic test driver for kernel-doc parsing and output generation from the YAML corpus, plus helper classes for whitespace-normalized comparisons.
- Important symbols/config: `GenerateKdocItem.run_test()` patches `open()` to feed source strings into `KernelDoc.parse_kdoc()` and compares produced `KdocItem`s; `gen_output()` normalizes timestamps/whitespace for `ManFormat` and `RestFormat`; `KernelDocDynamicTests.create_tests()` converts YAML entries into parser, source-to-output, and symbol-to-output unit methods at import time.
- Dependencies/integration: imports `yaml`, `KernelDoc`, `KdocItem`, `KdocConfig`, output formatters, and `CTransforms`; this is the core linkage between YAML fixtures and the Python kernel-doc implementation.
- Risks/study notes: dynamic method creation at import time means malformed YAML can break test discovery early; whitespace cleanup is intentionally lossy, so formatting regressions narrower than the normalization rules may escape detection.

## `sources/bpf-next/tools/unittests/test_kdoc_test_schema.py`
- Purpose: validates that `kdoc-test.yaml` conforms to `kdoc-test-schema.yaml`, while tolerating missing `jsonschema`.
- Important symbols/config: `TestYAMLSchemaValidation.setUpClass()` conditionally imports `Draft7Validator`; `test_kdoc_test_yaml_followsschema()` loads both YAML files and fails with aggregated messages if any schema errors are reported.
- Dependencies/integration: independent of parser/output code except for shared fixture files; uses `run_unittest()` as its standalone entry point.
- Risks/study notes: missing `jsonschema` only prints a warning and skips validation, so CI strength depends on environment; method name typo `followsschema` is cosmetic.

## `sources/bpf-next/tools/unittests/test_tokenizer.py`
- Purpose: dynamic unittest suite for `kdoc.c_lex.CTokenizer` tokenization and its special trimming of `/* private: */ ... /* public: */` regions.
- Important symbols/config: `tokens_to_list()` ignores space tokens for comparisons; `TESTS_TOKENIZER` covers token kinds, nesting levels, and illegal-token logging; `TESTS_PRIVATE` covers balanced/unbalanced private regions, nested structs, and `struct_group_tagged` cases; `build_test_class()` constructs unittest classes from the test tables.
- Dependencies/integration: imports `CToken`/`CTokenizer` and `run_unittest`; complements parser tests by validating the lower-level lexical/visibility preprocessing stage.
- Risks/study notes: private/public trimming behavior is highly heuristic and syntax-sensitive; dynamic class generation means test names come directly from dict keys, which is concise but harder to grep than static methods.

## `sources/bpf-next/tools/usb/Makefile`
- Purpose: build/install rules for USB user-space tools under `tools/usb`.
- Important symbols/config: includes shared kernel-tools make fragments, disables built-in rules (`MAKEFLAGS += -r`), sets `CFLAGS`/`LDFLAGS`, and builds two targets: `testusb` and `ffs-test` via generated `*-in.o` objects from sub-builds.
- Dependencies/integration: depends on `../scripts/Makefile.include` and `$(srctree)/tools/build/Makefile.include`; uses `OUTPUT` staging convention shared by kernel tools.
- Risks/study notes: clean target deletes all `*.o`, depfiles, and `.cmd` under `OUTPUT` or `.`; target list is fixed here and does not include the `ffs-aio-example` programs, which appear to be standalone examples outside the main build.

## `sources/bpf-next/tools/usb/ffs-aio-example/multibuff/device_app/aio_multibuff.c`
- Purpose: FunctionFS device-side AIO example that keeps multiple write buffers in flight to a bulk IN endpoint, using eventfd notifications and libaio.
- Important symbols/config: packed FS/HS USB descriptors and strings advertise one vendor-specific interface with two bulk endpoints; `struct io_buffer` tracks arrays of `iocb`/buffers and outstanding request counts; `init_bufs()`/`delete_bufs()` manage per-buffer pools; main loop waits for `FUNCTIONFS_ENABLE`, submits `BUFS_MAX` writes for each buffer set, and drains completions with `io_getevents()`.
- Dependencies/integration: depends on FunctionFS endpoint files (`ep0`, `ep1`), Linux AIO (`libaio.h`, `io_setup/io_submit/io_getevents`), eventfd, and USB descriptor macros from `<linux/usb/functionfs.h>`.
- Risks/study notes: `ready` is not initialized before first `handle_ep0()` result; only `ep1` is opened even though descriptors advertise IN and OUT endpoints, so this example is transmit-focused; completion handling decrements `requested` on the currently tracked buffer set rather than per-request object, which is fine for serialized rotation but worth understanding.

## `sources/bpf-next/tools/usb/ffs-aio-example/multibuff/host_app/Makefile`
- Purpose: tiny standalone build rule for the multibuffer host-side libusb test.
- Important symbols/config: resolves `libusb-1.0` flags via `pkg-config`, uses `gcc`, warns with `-Wall -Wextra`, and builds target `test` from `test.c`.
- Dependencies/integration: separate from kernel `tools/build` infrastructure; intended for manual example compilation.
- Risks/study notes: build assumes `pkg-config` and development headers for `libusb-1.0` are installed.

## `sources/bpf-next/tools/usb/ffs-aio-example/multibuff/host_app/test.c`
- Purpose: libusb host-side companion for the multibuffer FunctionFS example, repeatedly reading bulk data from the gadget.
- Important symbols/config: `struct test_state` holds libusb context/device/handle and whether a kernel driver was detached; `test_init()` finds vendor/product `0x1d6b:0x0105`, opens it, detaches and reclaims interface 0 if needed; `main()` reads endpoint descriptors from config 0 and loops on `libusb_bulk_transfer()`.
- Dependencies/integration: depends on libusb device enumeration and on the gadget exposing the expected VID/PID and interface layout from the paired device app.
- Risks/study notes: `test_exit()` is unreachable because `main()` loops forever; `libusb_config_descriptor` is not freed; only the first endpoint address is used, matching the device app’s write-only behavior.

## `sources/bpf-next/tools/usb/ffs-aio-example/simple/device_app/aio_simple.c`
- Purpose: simpler FunctionFS AIO example that keeps one asynchronous write on endpoint 1 and one asynchronous read on endpoint 2 active at a time.
- Important symbols/config: descriptor/string blocks mirror the multibuffer example; local `cpu_to_le16/32` macros are defined because static initializers cannot use runtime functions; main loop watches `ep0` and eventfd, submits `io_prep_pwrite()` for IN and `io_prep_pread()` for OUT when not already pending, and clears `req_in`/`req_out` from completion events.
- Dependencies/integration: uses FunctionFS, Linux AIO, eventfd, poll/select, and two data endpoints (`ep1`, `ep2`); host companion expects both directions active.
- Risks/study notes: `ready` is likewise uninitialized before first enable event; buffer contents are never initialized or interpreted, so this is transport plumbing only; completion dispatch identifies requests by `e[i].obj->aio_fildes`, tightly coupling logic to libaio internals.

## `sources/bpf-next/tools/usb/ffs-aio-example/simple/host_app/Makefile`
- Purpose: standalone build file for the simple host-side libusb example.
- Important symbols/config: same pattern as the multibuffer host Makefile, but SPDX tag is `GPL-2.0-only` instead of plain `GPL-2.0`.
- Dependencies/integration: requires `pkg-config` and `libusb-1.0`.
- Risks/study notes: minimal build logic; no install target or out-of-tree support.

## `sources/bpf-next/tools/usb/ffs-aio-example/simple/host_app/test.c`
- Purpose: libusb host-side peer for the bidirectional simple FunctionFS AIO example, continuously reading and writing bulk transfers.
- Important symbols/config: same `test_state` and `test_init()/test_exit()` pattern as the multibuffer host app; `main()` reads both endpoint addresses from interface 0 altsetting 0, then loops performing one IN and one OUT bulk transfer with the same static buffer.
- Dependencies/integration: expects the gadget descriptors from `aio_simple.c` and the same fixed VID/PID; uses libusb synchronous bulk transfers.
- Risks/study notes: cleanup is unreachable; config descriptor is not freed; using the same buffer for IN then OUT makes this a link/exercise harness, not a data-validation test.
