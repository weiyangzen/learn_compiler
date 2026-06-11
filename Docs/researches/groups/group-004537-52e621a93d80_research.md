## `sources/bpf-next/tools/perf/scripts/python/intel-pt-events.py`
- Purpose: `perf script` handler for Intel PT branch/instruction/source traces plus PTWRITE, power, PSB, event, and IFLAG packets; it selects `itrace` mode in `trace_begin()` and formats decoded samples in `process_event()`.
- Important symbols/config: heavy global state (`glb_args`, `glb_insn`, `glb_src`, `glb_disassembler`, `glb_switch_str`, `glb_stash_dict`) drives output mode, deferred context-switch display, and CPU/time interleaving; raw packet printers decode fixed layouts with `struct.unpack_from`.
- Dependencies/integration: imports perf Python helpers from `PERF_EXEC_PATH`, optional `LibXED` disassembly via `libxed.py`, and perf callbacks such as `perf_sample_insn()` / `perf_sample_srccode()`; `context_switch()` and `auxtrace_error()` are part of the perf script callback surface.
- Risks/study notes: broad `except:` paths hide setup/decode failures; output logic is stateful and cross-event; `print_evt()` appears to unpack EVD entries from the same buffer offset repeatedly instead of advancing `pos`; interleaving buffers all formatted output in memory before flushing.

## `sources/bpf-next/tools/perf/scripts/python/libxed.py`
- Purpose: thin `ctypes` wrapper around `libxed.so` for one-instruction decode/format, used by Intel PT scripts for inline disassembly.
- Important symbols/config: `xed_state_t`, `XEDInstruction` scratch buffers, and `LibXED.SetMode()` / `DisassembleOne()`; formatting is hard-coded to AT&T syntax (`xed_format_context(..., 2, ...)`) and 32-bit vs 64-bit mode is selected manually.
- Dependencies/integration: dynamically loads `libxed.so` or `/usr/local/lib/libxed.so`; exports a minimal object API consumed by `intel-pt-events.py`.
- Risks/study notes: ABI assumptions are brittle, especially the fixed 512-byte decoded-inst buffer and the hard-coded instruction length byte `inst.xedd[166]`; library load and decode failures are mostly silent.

## `sources/bpf-next/tools/perf/scripts/python/mem-phys-addr.py`
- Purpose: classifies `phys_addr` samples against `/proc/iomem` ranges and prints per-memory-type counts/percentages at trace end.
- Important symbols/config: immutable `IomemEntry`, `iomem` indexed by indentation level, `children` parent/child map, `load_mem_type_cnt` counter, and `event_name` captured from the first sample.
- Dependencies/integration: reads live `/proc/iomem`; expects perf `process_event()` dictionaries to contain `sample["phys_addr"]`; plugs into perf via `trace_begin()` and `trace_end()`.
- Risks/study notes: parent lookup assumes indentation in `/proc/iomem` implies a valid previously parsed parent and uses `assert`; `print_memory_type()` mutates parent counts by folding in children, so it is not idempotent; range lookup is linear over indent levels and depends on Python `bisect` with `key=` support.

## `sources/bpf-next/tools/perf/scripts/python/net_dropmonitor.py`
- Purpose: aggregates `skb:kfree_skb` drop locations and resolves them to kernel symbols for a final drop report.
- Important symbols/config: `drop_log` maps stringified instruction pointers to counts; `kallsyms` is a sorted `(address, name)` table populated at shutdown.
- Dependencies/integration: depends on `/proc/kallsyms` readability and perf event handler `skb__kfree_skb`; uses a custom binary search in `get_sym()`.
- Risks/study notes: symbolization is deferred to `trace_end()`, so failures leave raw addresses only; broad exception handling suppresses file and update errors; no per-reason/protocol breakdown, only location counts.

## `sources/bpf-next/tools/perf/scripts/python/netdev-times.py`
- Purpose: reconstructs RX/TX packet lifecycles across IRQ, softirq, NAPI, queue, xmit, free, and skb-copy tracepoints and prints timeline-style reports.
- Important symbols/config: global event buffers (`all_event_list`, `irq_dic`, `net_rx_dic`, `rx_skb_list`, `tx_queue_list`, `tx_xmit_list`, `tx_free_list`), `buffer_budget` overflow accounting, and CLI-like options parsed from `sys.argv` (`tx`, `rx`, `dev=`, `debug`).
- Dependencies/integration: consumes many perf tracepoint callbacks (`irq__*`, `napi__napi_poll`, `net__*`, `skb__*`) and relies on `Core`/`Util` helpers like `nsecs()` and `symbol_str()`.
- Risks/study notes: matching is mostly O(n) list scans by `skbaddr`; missing or reordered tracepoints can leave stale buffer state; the sort key uses `cmp_to_key(lambda a,b: a[EINFO_IDX_TIME] < b[EINFO_IDX_TIME])`, which is not a valid three-way comparator in Python and is a likely correctness bug.

## `sources/bpf-next/tools/perf/scripts/python/parallel-perf.py`
- Purpose: runs a `perf script` command in parallel by splitting work across CPUs and/or time ranges, with special Intel PT logic to balance trace density.
- Important symbols/config: `Work` manages subprocess lifecycle and per-job output directories; `OptPos` parses/removes perf options; `CPUTimeRange` and `SplitTimeRangesByTraceDataDensity()` derive balanced intervals from `--itrace=qqi` sampling; `ParallelPerf` owns CLI validation and orchestration.
- Dependencies/integration: shells out to `perf script --header-only` and additional `perf script` probes, writes `cmd.txt` / `out.txt` / `err.txt`, and optionally pipes output through another command.
- Risks/study notes: parsing assumes specific `perf script` line formats, especially CPU in leading `[N]`; many helpers use custom string parsing instead of `argparse`/structured APIs; `Work.Command()` builds an unused quoted copy and writes the unquoted joined command, so recorded commands may not be shell-safe.

## `sources/bpf-next/tools/perf/scripts/python/powerpc-hcalls.py`
- Purpose: accumulates PowerPC hypervisor-call latency statistics and prints count/min/max/average per opcode at trace end.
- Important symbols/config: `output` stores aggregate timings, `d_enter` tracks entry timestamps per CPU/opcode, and `hcall_table` maps numeric opcodes to names.
- Dependencies/integration: consumes `powerpc__hcall_entry` and `powerpc__hcall_exit` perf callbacks; uses `nsecs()` from perf Python utilities.
- Risks/study notes: matching is keyed only by `(cpu, opcode)`, so nested/reentrant identical hcalls on one CPU would overwrite state; unmatched exits are silently ignored.

## `sources/bpf-next/tools/perf/scripts/python/sched-migration.py`
- Purpose: GUI-oriented toy visualizer for runqueue load and task migration over time, building timeslices from scheduler events and rendering via `SchedGui`.
- Important symbols/config: `RunqueueSnapshot`, `TimeSlice`, `TimeSliceList`, and `SchedEventProxy` model per-CPU task sets, migration/wakeup events, and total load; `threads` caches PID-to-name mappings.
- Dependencies/integration: depends on perf scheduler callbacks plus GUI classes from `SchedGui` and `wx` at `trace_end()`; uses `EventHeaders` from `Core`.
- Risks/study notes: code is Python-2-biased; `find_time_slice()` uses `/` for midpoint calculation, which yields floats on Python 3 and breaks indexing; `RunqueueSnapshot.__repr__()` calls `origin_tostring()` which is not defined in this file.

## `sources/bpf-next/tools/perf/scripts/python/sctop.py`
- Purpose: periodically prints live syscall frequency totals, optionally filtered by command name and refresh interval.
- Important symbols/config: command-line parsing fills `for_comm` and `interval`; `syscalls = autodict()` stores counts; `print_syscall_totals()` clears counts after each refresh.
- Dependencies/integration: perf syscall enter callbacks (`raw_syscalls__sys_enter`, `syscalls__sys_enter`), `thread.start_new_thread()` for the periodic printer, and `Util.syscall_name()` / `clear_term()`.
- Risks/study notes: counter updates and periodic reads happen on different threads without synchronization; output is lossy by design because counts are reset every interval.

## `sources/bpf-next/tools/perf/scripts/python/stackcollapse.py`
- Purpose: emits folded stacks (`comm;frame;frame count`) suitable for flame graph tooling.
- Important symbols/config: `OptionParser` flags control whether to include comm/pid/tid, annotate kernel frames, and normalize Java names; `lines` is the final count map.
- Dependencies/integration: consumes generic perf `process_event(param_dict)` dictionaries, especially `callchain`, `symbol`, `dso`, `comm`, and `sample`.
- Risks/study notes: output semantics depend on perf’s callchain ordering and symbol resolution; Java cleanup is intentionally heuristic; good reference for how perf Python scripts consume raw `param_dict` without per-event callbacks.

## `sources/bpf-next/tools/perf/scripts/python/stat-cpi.py`
- Purpose: computes CPI (`cycles / instructions`) for perf stat interval samples, keyed by `(time, cpu, thread)`.
- Important symbols/config: `data` stores raw values by synthesized string key; `times`, `threads`, and `cpus` record observed dimensions; `stat__interval()` prints CPI for the current interval.
- Dependencies/integration: hooks perf stat-generated callbacks such as `stat__cycles*`, `stat__instructions*`, and `stat__interval`.
- Risks/study notes: `get()` assumes both events exist for every `(time,cpu,thread)` combination and will raise on sparse data; list-based uniqueness tracking is O(n).

## `sources/bpf-next/tools/perf/scripts/python/syscall-counts-by-pid.py`
- Purpose: reports syscall totals grouped by `comm` and PID, with optional filtering by command name or numeric PID.
- Important symbols/config: `for_comm`, `for_pid`, and nested `autodict()` storage `syscalls[comm][pid][id]`.
- Dependencies/integration: handles both raw and synthesized syscall enter callbacks and uses `Util.syscall_name()` for display.
- Risks/study notes: initialization relies on catching `TypeError` from `autodict` leaf values; final iteration order for comm/PID groups is not explicitly sorted.

## `sources/bpf-next/tools/perf/scripts/python/syscall-counts.py`
- Purpose: simpler system-wide syscall counter, optionally filtered by command name.
- Important symbols/config: `for_comm` controls filtering; `syscalls = autodict()` counts by syscall ID.
- Dependencies/integration: same perf syscall enter callback pattern as the PID-aware variant.
- Risks/study notes: minimal script with the same `TypeError`-for-initialization pattern; useful as the smaller baseline before reading `syscall-counts-by-pid.py` or `sctop.py`.

## `sources/bpf-next/tools/perf/scripts/python/task-analyzer.py`
- Purpose: detailed `sched_switch` trace analyzer that prints per-run task timelines and optional summaries, CSV exports, filtering, highlighting, renaming, and inter-arrival statistics.
- Important symbols/config: global `args`, `_COLORS`, `db`, `Task`, `Timespans`, and `Summary`; `trace_begin()` parses CLI state and initializes headers, while `sched__sched_switch()` is the only event consumer.
- Dependencies/integration: depends on perf `sched:sched_switch` samples with raw `perf_sample_dict["sample"]["time"]`; output can go to stdout or CSV files and uses `decimal.Decimal` to avoid timestamp rounding drift.
- Risks/study notes: `_record_cleanup()` rebinds a local slice and does not actually trim caller lists, so non-summary mode still accumulates history; `quit()` is used as a control-flow exit when passing the time limit; extensive formatting logic makes this file a good study target for perf script UX, but not for simplicity.

## `sources/bpf-next/tools/perf/tests/api-io.c`
- Purpose: unit tests for low-level buffered I/O helpers in `api/io.h`, covering character, hex, decimal, and line parsing.
- Important symbols/config: `make_test_file()`, `setup_test()`, `cleanup_test()`, and `EXPECT_EQUAL`/`EXPECT_EQUAL64`; tests exercise `io__get_char`, `io__get_hex`, `io__get_dec`, and `io__getline`.
- Dependencies/integration: uses temporary files under `/tmp`, `io__init()`, and the perf test harness via `DEFINE_SUITE`.
- Risks/study notes: asserts hard-code parser return conventions like `-1` for EOF and `-2` for parse failure, so this doubles as ABI documentation for the I/O helpers.

## `sources/bpf-next/tools/perf/tests/backward-ring-buffer.c`
- Purpose: verifies overwrite/backward ring-buffer support by recording `syscalls:sys_enter_prctl/overwrite/` and reading samples from overwrite mmaps.
- Important symbols/config: `NR_ITERS`, `testcase()` renaming the process repeatedly, `count_samples()` validating only `PERF_RECORD_SAMPLE` and `PERF_RECORD_COMM`, and `do_test()` wrapping mmap/enable/disable/read.
- Dependencies/integration: uses `evlist`, overwrite mmaps, `parse_events`, and perf mmap readers.
- Risks/study notes: the second `do_test()` reuses `sample_count`/`comm_count` without resetting and is not followed by a second explicit count assertion, so coverage of the small-ring case is weaker than the first pass.

## `sources/bpf-next/tools/perf/tests/bitmap.c`
- Purpose: confirms round-trip conversion between CPU-map strings and Linux bitmaps.
- Important symbols/config: `get_bitmap()` builds a bitmap from `perf_cpu_map__new()`, `test_bitmap()` prints it with `bitmap_scnprintf()`, and `NBITS` bounds the test space.
- Dependencies/integration: relies on `perf_cpu_map` iteration and kernel bitmap helpers; exposed as a simple perf test suite.
- Risks/study notes: coverage is formatting-focused and bounded to `NBITS=100`; good quick reference for how perf CPU maps are projected into generic kernel bitmaps.

## `sources/bpf-next/tools/perf/tests/bp_account.c`
- Purpose: validates breakpoint/watchpoint slot accounting and attribute mutation with `PERF_EVENT_IOC_MODIFY_ATTRIBUTES`.
- Important symbols/config: `__event()` builds breakpoint/watchpoint `perf_event_attr`s, `detect_cnt()` probes slot counts, `detect_ioctl()` checks ioctl support, `detect_share()` checks whether breakpoint/watchpoint resources share hardware slots, and `bp_accounting()` exercises mutation.
- Dependencies/integration: uses raw `sys_perf_event_open`, hardware breakpoint constants, and the perf test harness; architecture support is gated by `BP_ACCOUNT_IS_SUPPORTED`.
- Risks/study notes: resource detection is empirical and capped at 100 slots; results depend on architecture capabilities and kernel support for the modify-attributes ioctl.

## `sources/bpf-next/tools/perf/tests/bp_signal.c`
- Purpose: stress-tests breakpoint/watchpoint overflow signaling, including nested signal delivery and RF/EFLAGS handling on x86-style debug exceptions.
- Important symbols/config: three events (`fd1`, `fd2`, `fd3`) cover breakpoint-on-test-function, breakpoint-on-signal-handler, and watchpoint-on-variable; custom x86_64 asm `__test_function` forces code and data traps on one instruction.
- Dependencies/integration: uses async signal delivery configured via `fcntl(F_SETSIG/F_SETOWN)` and `PERF_EVENT_IOC_ENABLE/DISABLE`; counts are validated by reading event fds.
- Risks/study notes: signal handlers call `ioctl`, which is not async-signal-safe but is intentional for this test; behavior is highly architecture/exception-model dependent and guarded by `BP_SIGNAL_IS_SUPPORTED`.

## `sources/bpf-next/tools/perf/tests/bp_signal_overflow.c`
- Purpose: verifies sampled breakpoint overflow signaling at a configured `sample_period`.
- Important symbols/config: `EXECUTIONS`, `THRESHOLD`, `sig_handler()` overflow counter, and `bp_count()` for final event count readback.
- Dependencies/integration: opens one breakpoint on `test_function`, configures SIGIO delivery, runs the function many times, then checks both raw execution count and overflow count.
- Risks/study notes: success depends on timely signal delivery and on the event counting semantics matching `EXECUTIONS / THRESHOLD` exactly; this is a narrower variant of `bp_signal.c`.

## `sources/bpf-next/tools/perf/tests/builtin-test.c`
- Purpose: main `perf test` command implementation and harness, including suite registration, filtering, parallel/sequential execution, skip handling, workloads, and leak checks.
- Important symbols/config: `generic_tests`, `arch_tests`, `workloads`, `start_test()` / `finish_test()`, `build_suites()`, and CLI flags like `--skip`, `--dont-fork`, `--sequential`, `--runs-per-test`, `--workload`, and `--objdump`.
- Dependencies/integration: integrates nearly all perf unit/script tests, `run-command` child management, `/proc/self/fd` leak detection, and signal trapping around forked children.
- Risks/study notes: control flow is complex because it mixes child stderr polling, signal-based aborts, exclusive-test scheduling, and dynamic script-suite discovery; this file is the key entry point for understanding how standalone tests are surfaced to users.

## `sources/bpf-next/tools/perf/tests/code-reading.c`
- Purpose: validates that perf’s object-code reader (`dso__data_read_offset`) returns the same bytes as `objdump` for sampled IP regions in user and kernel code.
- Important symbols/config: `tested_section` RB-tree deduplication, objdump parsers (`read_objdump_chunk/line/output`), `read_object_code()`, and `do_test_code_reading()` which records real samples from synthetic filesystem/sort/syscall activity.
- Dependencies/integration: depends on `machine`, `thread`, `map`, `dso`, `evlist`, live perf recording, external `objdump`, and optional kernel-module decompression.
- Risks/study notes: many platform-specific heuristics are embedded, including RISC-V objdump workarounds and special handling for kcore/kallsyms inaccuracies; useful as a high-value reference for cross-checking perf’s symbol/map/data stack.

## `sources/bpf-next/tools/perf/tests/cpumap.c`
- Purpose: tests CPU-map synthesis, string formatting, merge, intersection, and equality semantics.
- Important symbols/config: `process_event_mask`, `process_event_cpus`, and `process_event_range_cpus` validate the different serialized CPU-map encodings; helpers cover `perf_cpu_map__merge`, `perf_cpu_map__intersect`, and `perf_cpu_map__equal`.
- Dependencies/integration: relies on synthetic perf CPU-map events and the perf CPU-map API.
- Risks/study notes: tests also verify refcount behavior after merge/intersect, so this is a good compact map-API reference rather than only a formatting test.

## `sources/bpf-next/tools/perf/tests/demangle-java-test.c`
- Purpose: regression tests for Java symbol demangling.
- Important symbols/config: fixed `(mangled, demangled)` table passed through `dso__demangle_sym()`.
- Dependencies/integration: exercises the generic demangler exposed via `symbol.h` and returns a normal perf test status.
- Risks/study notes: coverage is table-driven and limited to representative signatures; failures log both input and expected output.

## `sources/bpf-next/tools/perf/tests/demangle-ocaml-test.c`
- Purpose: regression tests for OCaml symbol demangling, including cases that should remain unmangled.
- Important symbols/config: fixed test table includes `NULL` expected output for plain `main`.
- Dependencies/integration: same `dso__demangle_sym()` pathway as the Java test.
- Risks/study notes: checks both successful demangles and “do not demangle” behavior, which is useful when studying demangler dispatch rules.

## `sources/bpf-next/tools/perf/tests/demangle-rust-v0-test.c`
- Purpose: regression tests for Rust v0 symbol demangling across traits, closures, generics, lifetimes, arrays, and statics.
- Important symbols/config: substantial table of mangled-to-human-readable expectations run through `dso__demangle_sym()`.
- Dependencies/integration: shares the symbol demangling API used by the other language tests.
- Risks/study notes: this file is mostly corpus coverage; it is the best visible source here for what perf expects from its Rust demangler.

## `sources/bpf-next/tools/perf/tests/dlfilter-test.c`
- Purpose: end-to-end test of the dlfilter C API by synthesizing a `perf.data`, compiling a tiny test program, and running `perf script --dlfilter ...` against API-versioned filter shared objects.
- Important symbols/config: `test_data` bundles machine paths, symbol addresses, and filenames; `write_attr/comm/mmap/sample()` synthesize the stream; `check_filter_desc()` validates dlfilter metadata; `run_perf_script()` tests both normal and “early” modes.
- Dependencies/integration: requires `gcc`, a runnable `perf` binary, dlfilter `.so` files under the perf install tree, and perf header/synthetic-event APIs.
- Risks/study notes: shell command construction is string-based and path-sensitive; the test is environment-heavy and may skip if tools or dlfilters are absent; only API versions `0` and `2` are covered.

## `sources/bpf-next/tools/perf/tests/dso-data.c`
- Purpose: validates DSO data reads, cache behavior, and fd-limit eviction/reopen logic.
- Important symbols/config: `test_file()` creates predictable temp contents, `offsets[]` defines exact read expectations, `test__dso_data_cache()` stresses the open-fd cache, and `test__dso_data_reopen()` verifies eviction/reopen order under low `RLIMIT_NOFILE`.
- Dependencies/integration: uses `dso__data_read_offset`, `dsos` container management, `/proc/self/fd` counting, and explicit `setrlimit()`.
- Risks/study notes: the tests mutate process-wide fd limits and rely on Linux `/proc`; this file is a good guide to perf’s DSO file-cache policy under resource pressure.

## `sources/bpf-next/tools/perf/tests/dwarf-unwind.c`
- Purpose: checks DWARF user-stack unwinding against a known call chain ending in `bsearch()` from a shared library.
- Important symbols/config: `MAX_STACK`, `unwind_entry()` expected-frame table, `NO_TAIL_CALL_ATTRIBUTE`/barrier to preserve frames, and `test_dwarf_unwind__krava_*()` to build a stable stack.
- Dependencies/integration: uses `test__arch_unwind_sample()`, `unwind__get_entries()`, live `machine`/`thread` setup, and global `callchain_param`.
- Risks/study notes: correctness depends on compiler optimizations, symbol availability, unwind support, and callchain order; the test explicitly runs both caller and callee ordering modes.

## `sources/bpf-next/tools/perf/tests/event-times.c`
- Purpose: verifies that `time_enabled` and `time_running` are equal for several event-attachment modes.
- Important symbols/config: multiple `attach__*` helpers cover exec-enabled, current-thread enabled/disabled, and CPU enabled/disabled attachment; `test_times()` reads back `perf_counts_values`.
- Dependencies/integration: uses `cpu-clock:u`, `evlist`, `evsel`, workload spawning, and per-thread/per-cpu open helpers.
- Risks/study notes: `detach__disable()` currently calls `evsel__enable()` instead of a disable helper, which looks suspicious relative to its name and intent; some CPU-wide cases can legitimately skip on `-EACCES`.

## `sources/bpf-next/tools/perf/tests/event_groups.c`
- Purpose: probes whether mixing hardware, software, and uncore PMU events into one group succeeds or fails as expected.
- Important symbols/config: `types[]`/`configs[]` enumerate one hw, one sw, and one detected uncore event; `setup_uncore_event()` picks a known uncore PMU; `run_test()` predicts failure when hw and uncore appear together.
- Dependencies/integration: uses `perf_pmus__scan()`, raw `sys_perf_event_open()`, and perf’s PMU discovery.
- Risks/study notes: strongly environment-dependent because uncore PMU names/configs are architecture-specific and may require permissions; expected-failure logic is intentionally narrow and encoded via bit tests.

## `sources/bpf-next/tools/perf/tests/event_update.c`
- Purpose: validates synthesis of `PERF_RECORD_EVENT_UPDATE` records for unit, scale, name, and CPU-map changes.
- Important symbols/config: `process_event_*` validators inspect the serialized update record bodies; `test__event_update()` allocates an event id, mutates `evsel` fields, and synthesizes each update.
- Dependencies/integration: uses default `evlist` creation, synthetic-event helpers, and CPU-map deserialization.
- Risks/study notes: the scale check uses exact floating-point equality on `0.123`, which is acceptable here only because both producer and consumer are in-process and share the same representation.

## `sources/bpf-next/tools/perf/tests/evsel-roundtrip-name.c`
- Purpose: ensures that parsed event names round-trip through `evsel__name()` for hardware, software, and cache events.
- Important symbols/config: `perf_evsel__name_array_test()` handles fixed-name arrays; `perf_evsel__roundtrip_cache_name_test()` enumerates cache type/op/result combinations and uses `__evsel__hw_cache_type_op_res_name()`.
- Dependencies/integration: relies on `parse_event()`, `evlist`, and evsel name-formatting helpers.
- Risks/study notes: cache-event parse failures are treated as “possibly unsupported PMU” and skipped within that loop, so the test mixes parser validation with platform capability probing.

## `sources/bpf-next/tools/perf/tests/evsel-tp-sched.c`
- Purpose: checks tracepoint field metadata for `sched_switch` and `sched_wakeup`, especially field size and signedness.
- Important symbols/config: `evsel__test_field()` validates `tep_format_field` properties; test cases are registered with a skip reason of `"permissions"`.
- Dependencies/integration: depends on tracepoint parsing (`evsel__newtp`) and libtraceevent field descriptors.
- Risks/study notes: field sizes are ABI-sensitive, especially `prev_state` using `sizeof(long)`; this is a compact example of perf validating tracepoint format parsing rather than runtime counting.
