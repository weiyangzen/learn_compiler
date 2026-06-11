## `sources/perfetto/test/trace_processor/diff_tests/parser/pprof/tests_pprof.py`
- Purpose: diff-test coverage for pprof ingestion into Perfetto aggregate profile tables and stack-profile tables.
- Important symbols: `PprofParser(TestSuite)` with tests for single-metric CPU, multi-metric pprof, sample counting, flamegraph frame/value extraction, and `stack_profile_mapping` joins.
- Dependencies/integration: uses `DataPath(...pprof)` fixtures plus `DiffTestBlueprint`, querying `__intrinsic_aggregate_profile`, `__intrinsic_aggregate_sample`, `stack_profile_callsite/frame/mapping`.
- Risks/study notes: asserts exact floating-point totals and row ordering; good map of the SQL surface expected from the pprof parser, especially profile/sample separation by `sample_type_type`.

## `sources/perfetto/test/trace_processor/diff_tests/parser/primes/tests.py`
- Purpose: smoke tests for `.primestrace` parsing into generic `slice` and `track` tables.
- Important symbols: `PrimesTraceParser(TestSuite)` with one slice query and one track query over `primes_trace_for_test.primestrace`.
- Dependencies/integration: validates parser output via ordinary trace processor schema rather than parser-private tables.
- Risks/study notes: low semantic coverage; mostly confirms the parser emits stable IDs/names and non-null track names for a sample trace.

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_parent_pid_tracking_1.py`
- Purpose: synthetic trace generator for parent-PID tracking when a worker thread’s TGID is known before fork.
- Important symbols: `synth_common.create_trace()`, `add_process`, `add_thread`, `add_newtask`; child process `20` is forked from thread `11` with `flags=0`.
- Dependencies/integration: emits serialized proto to stdout for `Path(...)`-based parser tests.
- Risks/study notes: imports `CLONE_THREAD` but does not use it; scenario is specifically “fork from non-main thread with prior process-tree knowledge”.

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_parent_pid_tracking_2.py`
- Purpose: synthetic trace for the same parent-PID problem, but with thread/process association resolved only after the fork.
- Important symbols: fork event precedes `add_process(10,...)` and `add_thread(11,10,...)`, forcing deferred reconciliation.
- Dependencies/integration: same `synth_common` trace-builder path as the previous file.
- Risks/study notes: exercises out-of-order process-tree vs ftrace ingestion; useful for studying tracker backfilling logic.

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_exec.py`
- Purpose: synthetic fork-then-exec style lifecycle test.
- Important symbols: parent `10`, child `11`, `add_newtask`, `add_sched`, process scrape packets, `add_rename(... new_comm='true_name')`, later process scrape with `true_process_name`.
- Dependencies/integration: combines scheduler, task creation, rename, and proc-scrape sources to test final process/thread naming.
- Risks/study notes: separates thread rename from process scrape rename; expected end state distinguishes process name (`true_process_name`) from thread name (`true_name`).

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_short_lived_1.py`
- Purpose: synthetic short-lived child process that exits before `/proc` scraping can provide a true process name.
- Important symbols: `add_newtask`, `add_sched`, `add_process_free`.
- Dependencies/integration: validates tracker fallback to fork-time `new_comm`.
- Risks/study notes: intentionally minimal; useful boundary case for process lifetime shorter than scraper latency.

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/process_tracking_short_lived_2.py`
- Purpose: short-lived child that renames before disappearing, simulating exec-like renaming without later process scrape.
- Important symbols: same as short-lived_1 plus `add_rename(... new_comm='true_name')`.
- Dependencies/integration: checks rename wins over initial fork name for final thread/process naming.
- Risks/study notes: no `process_free`; test focuses on rename precedence rather than cleanup.

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/reused_thread_print.py`
- Purpose: synthetic TID reuse case around atrace begin/end matching and thread identity reuse.
- Important symbols: original process `11` emits `atrace_begin/end`, exits, then TID `11` is reused via `add_newtask(... flags=CLONE_THREAD)` and renamed to `true_name`; begin on parent TID `10`, end on reused TID `11`.
- Dependencies/integration: mixes process tracking and atrace synchronization semantics.
- Risks/study notes: explicitly encodes “abuse” of sync events across threads; high-value regression case for UTID reuse and slice closure behavior.

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/synth_process_tracking.py`
- Purpose: main synthetic trace for complex process/thread tracking scenarios.
- Important symbols: repeated `add_sched`, `add_newtask`, `add_process`, `add_thread`; covers missing proc entries, late-created threads, nested thread spawning, process fork without `CLONE_THREAD`, and TID recycling.
- Dependencies/integration: drives most assertions in `process_tracking/tests.py`.
- Risks/study notes: best single study artifact for tracker semantics; comments describe intended SQL-visible outcomes, including unjoinable threads and fresh UTIDs for recycled TIDs.

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/tests.py`
- Purpose: comprehensive parser-level validation of process/thread tracking, naming, parentage, machine IDs, runtime counters, idle-thread detection, kthread metadata, and related regressions.
- Important symbols: `ProcessTracking(TestSuite)`, `TraceInjector` for `machine_id`, inline `TextProto` traces, and many SQL checks over `thread`, `process`, `sched`, `counter`, `stats`, and arg extraction.
- Dependencies/integration: consumes all local synthetic generators plus fixture traces like `compact_sched.pb`, `arcvm_trace.pb.gz`, and `track_event_process_rename.pftrace`.
- Risks/study notes: broad contract surface; important invariants include multiple rows per reused TID, `parent_upid` resolution from non-main threads, `is_idle == pid=0`, explicit handling of `process_start_from_boot`, and `cmdline_is_comm` effects on main-thread naming.

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/deobfuscation_tests.py`
- Purpose: targeted tests for Java deobfuscation in profile parsing.
- Important symbols: `Deobfuscation(TestSuite)` with fallback-to-default-package behavior and deobfuscated symbol count for a zipped perf-data fixture.
- Dependencies/integration: queries `stack_profile_frame.deobfuscated_name`; uses both synthetic textproto and archived trace data.
- Risks/study notes: validates package inference fallback when mapping paths are not enough; count-based assertion is coarse but useful for regression detection.

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/heap_profile_deobfuscate_test.sql`
- Purpose: reusable SQL assertion for heap-profile deobfuscation tests.
- Important symbols: `SELECT deobfuscated_name, mapping, rel_pc FROM stack_profile_frame ORDER BY name`.
- Dependencies/integration: consumed by `tests_heap_profiling.py` against multiple trace variants.
- Risks/study notes: intentionally narrow; only checks frame-level deobfuscation output, not allocations or callsites.

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/r8_retrace_compat/tests.py`
- Purpose: compatibility suite for Perfetto deobfuscation against R8 retrace semantics.
- Important symbols: `R8RetraceCompat(TestSuite)` covering inline positions, horizontal/vertical class merging, overloads, removed arguments, and staticized methods.
- Dependencies/integration: uses `stack_profile_frame` and `stack_profile_symbol` as the observable retrace output, especially `symbol_set_id`, `line_number`, and `inlined`.
- Risks/study notes: comments document the mapping semantics being modeled; `inline_positions` is the highest-signal test because it exercises line-based inline-chain reconstruction.

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests.py`
- Purpose: broad profiling-parser suite spanning smaps, heap graphs, perf samples, annotations, counter followers, and intrinsic perf counter-set tables.
- Important symbols: `Profiling(TestSuite)`, `Metric('profiler_smaps')`, `experimental_flamegraph`, `experimental_annotated_callstack`, `perf_sample`, `perf_counter_track`, and intrinsic tables like `__intrinsic_perf_counter_set`.
- Dependencies/integration: mixes inline textprotos, local textproto fixtures, and binary traces to validate parser output against both user-facing and intrinsic schema.
- Risks/study notes: several tests are regression-focused (`heap_graph_huge_size`, empty callstack, follower counters); good reference for perf-sample clock/counter modeling and annotation taxonomy (`aot`, `interp`, `common-frame-interp`).

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_heap_graph.py`
- Purpose: dedicated heap-graph parser tests for object/class/reference tables, flamegraphs, bitmap fields, root ordering, superclass links, native size, and runtime-internal edges.
- Important symbols: `ProfilingHeapGraph(TestSuite)`, repeated `experimental_flamegraph('graph', ...)`, joins across `heap_graph_object/class/reference/primitive/object_data`.
- Dependencies/integration: uses many local textproto fixtures and one large system-server trace to validate both parser tables and stdlib-facing flamegraph behavior.
- Risks/study notes: strong coverage of deobfuscation, duplicate roots, multi-location class names, interleaving across UPIDs, and synthetic reference creation for `runtime_internal_object_id`.

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_heap_profiling.py`
- Purpose: heap-profile parser tests, especially deobfuscation, JIT naming, and dump-max semantics.
- Important symbols: `ProfilingHeapProfiling(TestSuite)`, reuse of `heap_profile_deobfuscate_test.sql`, and checks over `heap_profile_allocation`.
- Dependencies/integration: exercises textproto fixtures representing heapprofd dump variants.
- Risks/study notes: `dump_max_legacy` vs `dump_max` encode behavior differences in allocation counts; concise but important for backwards compatibility.

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_llvm_symbolizer.py`
- Purpose: validates offline LLVM-based symbolization and flamegraph generation from symbolized samples.
- Important symbols: `ProfilingLlvmSymbolizer(TestSuite)`, `stack_profile_symbol`, `experimental_flamegraph('perf', ...)`, stats counter `symbolization_tmp_build_id_not_found`.
- Dependencies/integration: depends on external-style trace assets with symbol data, but assertions stay at SQL layer.
- Risks/study notes: line/source fields are mostly null in shown outputs, so the key contract is symbol presence and tree shape rather than source attribution.

## `sources/perfetto/test/trace_processor/diff_tests/parser/sched/cpu_frequency_limits_test.sql`
- Purpose: reusable SQL to extract CPU min/max frequency limit counters.
- Important symbols: filters `counter_track.name GLOB "* Freq Limit"` and normalizes labels with `REPLACE(name, " Freq Limit", "")`.
- Dependencies/integration: used by sched parser tests for both textproto and systrace inputs.
- Risks/study notes: depends on exact counter naming convention; if names change, both parser and test query break.

## `sources/perfetto/test/trace_processor/diff_tests/parser/sched/sched_cpu_util_cfs_test.sql`
- Purpose: reusable SQL for CPU util/capacity/number-running counters.
- Important symbols: `name GLOB "Cpu ? Cap" OR ... "Cpu ? Util" OR ... "Cpu ? Nr Running"`.
- Dependencies/integration: used by sched parser tests to validate emitted counter tracks.
- Risks/study notes: pattern only matches single-digit CPU IDs because of `?`; adequate for current fixtures, brittle for `Cpu 10`.

## `sources/perfetto/test/trace_processor/diff_tests/parser/sched/tests.py`
- Purpose: parser tests for scheduler-adjacent counters: CPU frequency min/max limits and CFS util/capacity/nr_running, including `machine_id` propagation.
- Important symbols: `SchedParser(TestSuite)`, `TraceInjector(['ftrace_events'], {'machine_id': 1001})`.
- Dependencies/integration: runs the reusable SQL files against textproto and systrace fixtures.
- Risks/study notes: coverage is counter-centric, not sched-slice centric; naming and timestamp normalization are the key contracts.

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/clocks_align_test.sql`
- Purpose: verifies timestamp alignment between `perf_sample` data and slice stacks inside a combined archive trace.
- Important symbols: `INCLUDE PERFETTO MODULE slices.stack`, `SPAN_JOIN`, intermediate `slice_stack` and `perf_stack` tables, recursive callsite reconstruction, final `misaligned_count`.
- Dependencies/integration: consumes `perf_sample`, `slice_with_stack_id`, `stack_profile_symbol/frame/callsite`.
- Risks/study notes: sophisticated SQL; normalizes symbol names and inlines to compare whole stacks, so it is a strong end-to-end alignment check.

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/perf_test.sql`
- Purpose: SQL emulation of `simpleperf report --print-event-count`.
- Important symbols: counter delta computation via `LAG`, join of `counter` deltas to `perf_sample` by `(ts, perf_session_id, cpu)`, symbol fallback formatting using mapping basename plus `rel_pc`.
- Dependencies/integration: used by simpleperf parser tests over `perf.data`.
- Risks/study notes: assumes counter values are cumulative and sample timestamps line up exactly with counter timestamps.

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/perf_with_add_counter_test.sql`
- Purpose: variant of simpleperf report SQL for traces with extra follower counters.
- Important symbols: `named_counter` CTE separates `cpu-cycles`, `instructions`, and `others`, then aggregates by stack/sample identity.
- Dependencies/integration: used against `perf_with_add_counter.data`.
- Risks/study notes: explicitly guards against unexpected counters through the `others` column, which makes parser regressions visible.

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/stacks_test.sql`
- Purpose: reconstructs distinct resolved stack strings from perf callsites.
- Important symbols: windowed `string_agg` over `stack_profile_symbol`, recursive `child` CTE walking `stack_profile_callsite.parent_id`, final `DISTINCT name`.
- Dependencies/integration: reused by both simpleperf and zip tests.
- Risks/study notes: only includes a whitelist of symbols `main,A,B,C,D,E`; designed for compact fixture validation, not generic stack reconstruction.

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/tests.py`
- Purpose: end-to-end simpleperf parser suite covering report output parity, counter tracks, build IDs, clock alignment, cmdline, synthetic events, missing CPUs, unwinding, JIT/APK symbolization, SPE data, summary trees, and global counters.
- Important symbols: `Simpleperf(TestSuite)`, extensive reuse of the SQL helpers, `INCLUDE PERFETTO MODULE linux.perf.spe` and `linux.perf.samples`.
- Dependencies/integration: validates core simpleperf ingestion into `perf_session`, `perf_counter_track`, `perf_sample`, `stack_profile_*`, `thread`, `process`, and derived stdlib views.
- Risks/study notes: comments note one intentional mismatch with simpleperf around thread renames; this file is the main spec for supported perf.data features in this subset.

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf_proto/tests.py`
- Purpose: parser tests for a `simpleperf_proto` input format built directly from synthetic records.
- Important symbols: `SimpleperfProto(records=[...])`, assertions over `thread`, `stack_profile_mapping/frame/callsite`, `cpu_profile_stack_sample`, and stdlib `cpu_profiling_summary_tree`.
- Dependencies/integration: uses a purpose-built generator API instead of fixture files, making record semantics explicit.
- Risks/study notes: good format-onboarding reference; tests cover empty files, threads, mappings, callchains, invalid `symbol_id`, multi-thread cases, and summary aggregation.

## `sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests.py`
- Purpose: compressed-trace smoke test for baseline scheduler parsing.
- Important symbols: single `compressed.pb` query over `sched JOIN thread`.
- Dependencies/integration: verifies decompression plus core sched/thread ingestion.
- Risks/study notes: narrow but foundational; failures likely indicate catastrophic parser or decompressor regressions.

## `sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_compute_metrics.py`
- Purpose: smoke tests that compute derived metrics over parsed traces.
- Important symbols: thread CPU time aggregation query and `RUN_METRIC('android/android_proxy_power.sql')` followed by manual querying of `power_per_thread`.
- Dependencies/integration: bridges parser correctness with metric execution correctness.
- Risks/study notes: the proxy-power test mutates schema (`DROP VIEW device`, `CREATE TABLE device`), so it is also exercising metric configurability assumptions.

## `sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_json.py`
- Purpose: JSON trace parser smoke tests.
- Important symbols: one sched query and one slice-depth histogram on `sfgate.json`.
- Dependencies/integration: validates JSON import into standard `sched`, `slice`, and `track` tables.
- Risks/study notes: first test expects no sched rows, so success here includes “cleanly parse a trace without sched output”.

## `sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_sched_events.py`
- Purpose: smoke tests for sched-event parsing from a binary Android trace and a synthetic Python-generated trace.
- Important symbols: `SmokeSchedEvents(TestSuite)` with identical `sched JOIN thread` queries against two sources.
- Dependencies/integration: the synthetic case references `../../common/synth_1.py`, showing the parser accepts generator scripts as trace inputs.
- Risks/study notes: useful baseline for sched row shape and unfinished `dur = -1` handling.

## `sources/perfetto/test/trace_processor/diff_tests/parser/track_event/experimental_slice_layout_depth.py`
- Purpose: synthetic generator for async slices that start/end at adjacent boundaries, targeting layout-depth behavior.
- Important symbols: three track descriptors and three `add_track_event_slice("AsyncSlice", ts, dur, track=...)` calls with non-overlapping intervals.
- Dependencies/integration: consumed by `track_event/tests.py` through `Path(...)`.
- Risks/study notes: despite bug reference about same-time boundaries, the visible data uses consecutive non-overlapping 10 ms windows; the test outcome relies on the layout algorithm, not parser complexity.

## `sources/perfetto/test/trace_processor/diff_tests/parser/track_event/tests.py`
- Purpose: major TrackEvent parser suite covering thread/process track identity, typed args, track descriptors, descriptions/order, instant and legacy async events, atrace coexistence, counters, incremental counters, clock conversion, histogram name translation, flows, layout depth, descriptor merging, range-of-interest, machine IDs, track name resolution, and attached callstacks.
- Important symbols: `TrackEvent(TestSuite)`, heavy use of inline `TextProto`, `TraceInjector`, `EXTRACT_ARG`, `__intrinsic_track_event_callstacks`, and joins across `slice`, `track`, `thread_track`, `process_track`, `counter_track`, `args`, and `flow`.
- Dependencies/integration: this is the primary contract file for proto TrackEvent ingestion into both generic tables and parser-specific intrinsic views.
- Risks/study notes: very broad surface; notable edge cases are duplicate TIDs across processes, null name overrides, mixed clock domains, and propagation of source descriptor metadata into `source_arg_set_id`.

## `sources/perfetto/test/trace_processor/diff_tests/parser/translated_args/chrome_args_test.sql`
- Purpose: reusable SQL for translated-argument tests.
- Important symbols: `SELECT flat_key, key, int_value, string_value FROM args ORDER BY key, display_value, arg_set_id`.
- Dependencies/integration: shared by multiple translated-args tests.
- Risks/study notes: purely presentation-oriented; validates translation output as flattened `args` rows.

## `sources/perfetto/test/trace_processor/diff_tests/parser/translated_args/tests.py`
- Purpose: tests for translation-table-driven argument decoding and renamed track/slice output.
- Important symbols: `TranslatedArgs(TestSuite)`, use of `chrome_args_test.sql`, plus targeted queries for `slice.name` and process/process-counter track names.
- Dependencies/integration: validates translation of Java class names, Chrome histogram/user/performance-mark/trigger data, native symbols, and process track renaming.
- Risks/study notes: strongest contract is in flattened `args`; this is where translation-table payloads become user-visible SQL data.

## `sources/perfetto/test/trace_processor/diff_tests/parser/ufs/tests.py`
- Purpose: parser tests for UFS command accounting and per-tag slice creation.
- Important symbols: counter track `io.ufs.command.count` and slice tracks matching `io.ufs.command.tag*`.
- Dependencies/integration: validates that low-level UFS events become both counters and named slices.
- Risks/study notes: small but specific; command name rendering includes decorations like `(GID=0x16)`.

## `sources/perfetto/test/trace_processor/diff_tests/parser/zip/tests.py`
- Purpose: archive-container parsing tests for zip/tar.gz tokenization, multi-file ordering, combined logcat/proto traces, and multi-trace clock handling.
- Important symbols: `__intrinsic_trace_file`, reuse of `../simpleperf/stacks_test.sql`, and logcat timestamp bounding via min/max slice timestamps.
- Dependencies/integration: exercises container parsing plus downstream parsers selected by embedded file type (`proto`, `perf`, `symbols`).
- Risks/study notes: `processing_order` assertions are important ABI-like behavior for multi-file archives because they control symbol/trace pairing.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/android_slice_standardization.py`
- Purpose: synthetic trace generator feeding Android slice-standardization stdlib tests.
- Important symbols: SystemUI package/process setup, long `slices_to_standardize` list, paired `add_atrace_async_begin/end` per raw slice name.
- Dependencies/integration: produces a high-variety corpus of Android slice names with numbers, hashes, paths, hex values, handler signatures, and log-like text.
- Risks/study notes: generator is essentially a fuzz corpus for normalization logic; the visible file does not test output itself.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/battery_tests.py`
- Purpose: stdlib test for `android.battery` module.
- Important symbols: `Battery(TestSuite)`, inline battery packet, `INCLUDE PERFETTO MODULE android.battery`, query of `android_battery_charge`.
- Dependencies/integration: validates derived `power_mw` and field projection from raw battery proto fields.
- Risks/study notes: output shows `energy_counter_uwh` becomes null despite input presence, so module semantics are worth checking separately if that is unexpected.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/bitmaps.py`
- Purpose: stdlib tests for bitmap memory/count interval tables derived from a real SystemUI benchmark trace.
- Important symbols: `AndroidBitmaps(TestSuite)`, module `android.bitmaps`, tables `android_bitmap_counters_per_process`, `android_bitmap_count`, `android_bitmap_memory`.
- Dependencies/integration: joins derived counters back to `process`; validates intervalized bitmap state rather than raw heap objects.
- Risks/study notes: outputs include very large durations and values, so interval stitching and monotonic counter interpretation are core behaviors.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/cpu_cluster_tests.py`
- Purpose: stdlib tests for Android CPU cluster classification.
- Important symbols: `CpuClusters(TestSuite)`, `android.cpu.cluster_type` module, result table `android_cpu_cluster_mapping`.
- Dependencies/integration: uses inline `cpu_info` packets with capacities/frequencies to validate cluster-type inference (`little`, `medium`, `big`, or null).
- Risks/study notes: explicitly covers unsupported cardinalities and insufficient data; inference falls back from capacity to frequencies when capacity is absent.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/desktop_mode_tests.py`
- Purpose: stdlib tests for desktop-mode window lifetime reconstruction from statsd-style traces.
- Important symbols: `DesktopMode(TestSuite)`, module `android.desktop_mode`, table `android_desktop_mode_windows`.
- Dependencies/integration: uses multiple fixture traces covering add/update/remove, missing add/remove, session resets, multiple windows, and instance-id reuse.
- Risks/study notes: the contract clearly tolerates partial event streams by synthesizing `ts/dur` even when raw add/remove timestamps are null.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/frames_tests.py`
- Purpose: extensive stdlib tests for Android frame timeline and per-frame metrics.
- Important symbols: modules `android.frames.timeline` and `android.frames.per_frame_metrics`; tables/functions such as `android_frames`, `android_frames_layers`, `android_frames_choreographer_do_frame`, `android_first_frame_after`, `android_frames_overrun`, `android_cpu_time_per_frame`, `android_frame_stats`.
- Dependencies/integration: built atop graphics metric fixture traces, joining frame timeline slices with render/UI thread metadata and frame timeline IDs.
- Risks/study notes: one of the richer semantic specs in the subset; validates duplicate draw frames, missing actual-frame timeline IDs, per-layer expansion, and jank classification thresholds.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/gpu.py`
- Purpose: stdlib tests for GPU memory, frequency, and Mali power-state modules.
- Important symbols: `AndroidGpu(TestSuite)`, modules `android.gpu.memory`, `android.gpu.frequency`, `android.gpu.mali_power_state`.
- Dependencies/integration: uses both synthetic metric traces and real trace fixtures; queries derived interval tables rather than raw counters.
- Risks/study notes: output ordering is not globally sorted in `test_memory_gpu_per_process`, implying consumers should not assume ordering unless they request it.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/heap_graph_tests.py`
- Purpose: stdlib tests for higher-level heap-graph analyses: dominator tree, class aggregation, class summary tree, and heap stats.
- Important symbols: modules `android.memory.heap_graph.dominator_tree`, `.heap_graph_class_aggregation`, `.class_summary_tree`, `.heap_graph_stats`.
- Dependencies/integration: layered on top of heap-graph parser tables from local textproto fixtures.
- Risks/study notes: this file is the clearest view of stdlib heap analysis contracts, especially dominated-size/count propagation and aggregation by type.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/heap_profile_tests.py`
- Purpose: stdlib test for heap-profile summary-tree output.
- Important symbols: `HeapProfile(TestSuite)`, module `android.memory.heap_profile.summary_tree`, query of `android_heap_profile_summary_tree`.
- Dependencies/integration: consumes `system-server-native-profile` fixture and validates summarized self/cumulative allocation sizes.
- Risks/study notes: compact but important bridge from raw heap-profile callstacks to human-readable aggregation output.
