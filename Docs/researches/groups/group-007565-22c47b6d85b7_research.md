## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/tests_gpu_trace.py`
GPU parser diff-test suite covering counters, GPU metadata, render stages, Vulkan API slices, logs, compute kernels, flows, and machine-id handling. Key symbols are `GraphicsGpuTrace(TestSuite)` and many `DiffTestBlueprint`s using `Path`, `DataPath`, `TextProto`, `TraceInjector`, and SQL over `gpu`, `gpu_track`, `gpu_slice`, `gpu_counter_track`, `counter`, `args`, and `flow`. It integrates as the high-level regression surface for multiple graphics import paths, including legacy inline descriptors vs interned descriptors and stdlib modules such as `std.gpu.context`. Main risks are subtle semantic lock-in to current parser behavior, including odd legacy outcomes (`duplicate_ids_different_sequences` shows cross-sequence corruption-like behavior), reliance on argument-key filtering, and forward-looking counter zero-fill semantics. Study notes: this file is the map of expected graphics schema shape and corner cases; the paired synthetic traces/textprotos are the implementation clues.

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/vulkan_api_events.py`
Synthetic trace generator for Vulkan queue submit events. It depends on `synth_common.create_trace()` and emits two `add_vk_queue_submit` calls with different command-buffer arities, then serializes protobuf bytes to stdout. Its integration role is feeding `test_vulkan_api_events` in the graphics suite to verify `gpu_track/gpu_slice` materialization and argument extraction (`command_buffers[n]`, `pid`, `tid`, `submission_id`). Risk is minimal logic here; correctness mostly depends on `synth_common` encoding matching parser expectations. Study note: the second event is intentionally multi-buffer to exercise indexed arg extraction.

## `sources/perfetto/test/trace_processor/diff_tests/parser/gzip/tests.py`
Single regression test for gzip multi-stream input handling. `Gzip(TestSuite)` loads `sfgate-gzip-multi-stream.json.gz` via `DataPath` and validates that the parser can read slices from a concatenated gzip stream. Dependencies are only the diff-test harness and the generic `slice` table. Integration role is parser-format coverage rather than domain logic. Risk: because it only checks first 10 slices, decompression bugs that preserve early data but truncate later streams could slip through.

## `sources/perfetto/test/trace_processor/diff_tests/parser/instruments/tests.py`
Tests Apple Instruments XML/ZIP import, especially sampled stacks and symbolization. The SQL uses recursive CTEs over `instruments_sample`, `stack_profile_callsite`, `stack_profile_frame`, `stack_profile_mapping`, and `stack_profile_symbol` to reconstruct call paths and verify symbol/file/line attachment. Integration role is ensuring Instruments traces feed Perfetto’s shared stack-profile schema correctly. Risks are path-building complexity and dependence on symbol-set joins; malformed ancestry or duplicate symbols could break output ordering. Study note: compare `test_xml_stacks` vs `test_symbolized_stacks` to see raw-PC and symbolized-path modes.

## `sources/perfetto/test/trace_processor/diff_tests/parser/json/tests.py`
Large JSON trace-event parser regression suite. It covers string/numeric coercion for `pid/tid/ts/dur/tts/tdur`, ordering/nesting of `X/B/E/I/R/i/b/e` phases, metadata events (`M`), counters (`C`), async IDs including `id2` global/local string/int forms, thread-state (`T`), trailing commas/incomplete JSON tolerance, sort-index hints, and pid/tid zero behavior. Dependencies are the diff-test harness plus Perfetto SQL modules such as `slices.with_context`; the tests exercise tables like `slice`, `thread_or_process_slice`, `flow`, `counter`, `thread_state`, `sched`, `process`, and `args`. Integration role is effectively the contract for Chrome trace JSON ingestion. Risks are very high because many tests encode permissive behavior on malformed inputs and omission cases; parser refactors can regress edge-case compatibility easily. Study note: this file doubles as a feature matrix for supported trace-event semantics.

## `sources/perfetto/test/trace_processor/diff_tests/parser/memory/tests.py`
Memory parser tests focused on CMA allocation slices and Android DMA buffer tracking. It uses synthetic `TextProto` ftrace packets and validates `slice` creation (`mm_cma_alloc`) plus `EXTRACT_ARG` enrichment from intermediate migrate-range info, and a `mem.dma_buffer` track with size-based naming. Dependencies are ftrace event parsers for `cma_alloc_start/info/finish`, `mm_alloc_contig_migrate_range_info`, and `dma_heap_stat`. Integration role is ensuring kernel memory events become coherent counters/slices rather than raw-only records. Risk centers on pairing start/finish events and unit formatting (`1 kB`) assumptions.

## `sources/perfetto/test/trace_processor/diff_tests/parser/network/tests.py`
Network parser suite for RX/TX counters, TCP state slices, retransmits, GRO slices, and `kfree_skb` protocol decoding. Important tables are `counter`, `counter_track`, `slice`, `track`, and args extracted from ftrace-derived rows. It integrates multiple kernel event parsers into stable SQL-visible track naming like `* Received KB`, `TCP stream#*`, `Napi Gro Cpu *`, and `Kfree Skb IP Prot`. Risks include track-name string stability, protocol mapping assumptions, and duration synthesis for stateful events like `inet_sock_set_state`. Study note: the tests show which network events are modeled as counters vs slices.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/all_atoms_test.sql`
Query helper for statsd atom tests. It joins `track`, `slice`, and `args` and filters to track name `"Statsd Atoms"`, returning slice name plus argument key/display value. Integration role is generic validation of atom decoding across known and OEM atom sets. Risk is low, but it assumes atom import materializes slices on a specific track name and uses `display_value` rather than typed columns.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_binder.py`
Synthetic binder transaction/reply trace generator. It defines explicit process/thread IDs and uses `add_binder_transaction` twice so process A issues two transactions and processes B/C each host one reply. Dependencies are `synth_common` helpers and stdout protobuf serialization. Integration role is feeding the `android_binder` metric test, not raw table assertions. Risk: comments indicate kernel-space/process-id alignment matters, so changing thread IDs would invalidate transaction attribution.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_log_counts_test.sql`
Aggregate query over `android_logs` for count-based smoke/regression checks. It tests total rows, priority filters, tag matching, wildcard tag/message matches, and timestamp range predicates. Integration role is verifying parsed log table usability and SQL semantics on imported Android log traces. Risk is mainly data-fixture sensitivity; query logic itself is straightforward.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_log_msgs_test.sql`
Creates small views over `android_logs` to exercise grouping, ordering, case-varied wakelock message matching, and message passthrough. The final result unions top tags, bottom tags, wakelock-tag counts, and sample messages separated by sentinel rows. Integration role is richer validation of text-search behavior than the count query. Risk: output order depends on aggregate ordering and could be brittle if trace contents or SQLite tie behavior change.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_package_list.py`
Minimal synthetic package-list trace generator. It emits one package entry via `trace.add_package_list(1, 'com.my.pkg', 123, 456000)` and serializes the trace. Integration role is validating the `android_package_list` metric path, not generic tables. Risk is low; the file is intentionally tiny and only covers single-package happy path.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/args_string_filter_null_test.sql`
Negative SQL test for NULL comparison semantics on `args.string_value`. It intentionally uses `= NULL`, `!= NULL`, ordering comparisons with `NULL`, and `GLOB NULL`, expecting no rows. Integration role is guarding against non-SQL-standard NULL handling bugs in query execution or generated schemas. Risk is that this enshrines silent-empty behavior rather than surfacing misuse. Study note: paired with `IS NULL`/`IS NOT NULL` tests elsewhere.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/b120487929_test.sql`
Regression SQL for CPU freq/idle span joining. It builds `freq_view` and `idle_view` using window `lead`, joins them with `span_join`, intersects with an intrinsic time window, then normalizes idle-vs-freq states into `counter_view` for grouped duration totals. Integration role is coverage for virtual-table span logic on perfetto counters. Risk is complexity: correctness depends on partitioning by `cpu`, sentinel idle value `4294967295`, and window boundaries.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/flow_events_json_v1.json`
Chrome trace JSON fixture using legacy flow phases `s/t/f` plus `stackFrames`. It defines sender/receiver slices and two flow chains, with mixed string/numeric `sf` stack-frame references. Integration role is input for `test_flow_events_json_v1`, verifying flow edges can connect to enclosing `X` slices. Risk: semantics of matching flow points to slices are implicit in the fixture; hard to understand without the parser.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/flow_events_json_v2.json`
Chrome trace JSON fixture using `bind_id`, `flow_in`, and `flow_out` on regular slices and a `B/E` pair. It also includes `tts/tdur` so the same file drives thread-time assertions. Integration role is broader than v1: validates v2 flow import, additional incoming edge creation, and thread-time population on slices. Risk: mixed slice kinds (`X`, `B/E`, `i`) and overlapping flow flags make it a dense behavioral fixture.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/ftrace_with_tracing_start.py`
Synthetic trace for filtering ftrace data before a `service_event.tracing_started` timestamp. It emits sched switches both before and around `ts=100`; comments document which slices should be dropped and which retained. Dependencies are `synth_common` ftrace/sched helpers. Integration role is validating parser-side session-start filtering. Risk is off-by-one behavior at the exact boundary timestamp.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/oom_query_test.sql`
Complex OOM/RSS analysis query. It derives `file_rss`, `anon_rss`, and `oom_adj` views from process counters, joins them with `span_join`, computes per-oom-bucket RSS, then turns absolute values into diffs and finally into global rolling sums. Integration role is both a metric-like example and regression for span/window behavior on memory counters. Risk is high SQL complexity: multiple windows, zero-duration filtering, and category thresholds (`<0`, `<=0`, `<20`, `<700`, `<900`) are easy to regress.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/print_systrace_unsigned.py`
Synthetic ftrace generator for unsigned field formatting in `to_ftrace`. It creates `kfree` and `kmalloc` events using both small integers and near-`u64`-max values to verify they print as unsigned decimal rather than signed negatives. Dependencies are `synth_common` ftrace helpers and systrace conversion code. Integration role is ABI-format correctness for raw event rendering. Risk: strongly tied to exact kernel field signedness assumptions noted in comments.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_after_free.py`
Synthetic trace for `rss_stat` behavior when an `mm_struct` ID is reused after process death by another thread. It associates process 10 with `mm_id=0x1234`, frees the process, then emits a later event on tid 11 reusing that mm ID, which should not back-attribute to the dead process. Integration role is guarding lifecycle cleanup in RSS attribution. Risk: correctness depends on process-free ordering and mm-id cache invalidation.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_exit_mm.py`
Synthetic trace for exit-path `rss_stat` events where `curr=false` despite belonging to the exiting thread’s own mm. It emits live, exit-time, and post-free events for one process and documents the kernel rationale in comments. Integration role is a targeted regression for teardown attribution, likely newer logic given the 2026 copyright header. Risk: parser must distinguish legitimate exit-time `curr=false` from cross-thread reclaim events.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_legacy.py`
Legacy-kernel RSS fixture without `mm_id`. It shows ambiguous attribution when one process/thread changes another process’s RSS, including a kernel thread created with `newtask`. Integration role is preserving older fallback semantics when `mm_id` is absent. Risk is inherent ambiguity: the file documents that accurate attribution is impossible, so tests lock in heuristic behavior rather than truth.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id.py`
RSS fixture with `mm_id` and `curr` semantics. It demonstrates that `curr=false` events are dropped until a matching `curr=true` establishes ownership, after which cross-thread modifications can be attributed via `mm_id`. Integration role is the baseline contract for modern RSS attribution. Risk: ownership bootstrap and drop rules are subtle; regressions here will skew process memory histories.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id_clone.py`
RSS/mm-id fixture for clone scenarios. It models `vfork/posix_spawn`, later exec-like mm divergence, `CLONE_THREAD` shared-mm threads, and kernel-thread cloning, using `synth_common.CLONE_*` flags. Integration role is ensuring mm ownership transfer/share logic follows clone semantics. Risk is high because the meaning of `curr=true` changes across shared vs replaced mm spaces; this is one of the sharper lifecycle tests.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id_reuse.py`
RSS fixture for pid and mm-struct reuse after process death. It frees `parent_process`, creates a new task reusing tid 10 and mm `0x1234`, then emits a new RSS event that should belong to `new_process`. Integration role is lifecycle reset coverage for both pid and mm ownership maps. Risk: stale state could merge old/new processes silently.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/sched_blocked_proto.py`
Synthetic sched-blocked trace. It creates runnable-to-uninterruptible sched transitions followed by `sched_blocked_reason` events, with and without `io_wait`, plus an `unblock_pid`. Integration role is input for blocked-reason parsing into `thread_state` rows. Risk: timing is tight (`sched` then blocked_reason 1ns later), so parser ordering assumptions matter.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/sched_waking_raw_test.sql`
Query over raw `ftrace_event` plus `args` for `sched_waking`. It returns timestamp, event name, cpu, and typed/string args ordered by cpu/time. Integration role is validating raw-table ingestion for compact sched traces, separate from higher-level `thread_state` materialization. Risk is low; it is a direct inspection query.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/synth_oom.py`
Synthetic OOM/RSS trace generator for two processes with interleaved RSS file/anon updates and `oom_score_adj` changes. It builds the fixture consumed by `oom_query_test.sql`. Dependencies are `synth_common` helpers for `rss_stat` and `oom_score_update`. Integration role is controlled coverage for rolling OOM bucket aggregation. Risk: timestamps intentionally collide and interleave across processes, so any ordering changes affect downstream spans.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/syscall.py`
Synthetic syscall trace for AArch64. It sets system architecture, creates processes/threads, emits `sys_enter`/`sys_exit` pairs for syscall IDs 0 and 1, and expects named slices like `sys_io_setup`/`sys_io_destroy`. Integration role is syscall-name decoding and slice duration synthesis. Risk: architecture-to-syscall-table mapping is external; wrong arch or numbering would invalidate names.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests.py`
Primary general parsing diff-test suite. It spans sched parsing, raw ftrace rendering, counters, LMK/OOM events, Android logs, package metadata, flow events, triggers, chrome metadata, CPU info, remote clock sync, blocked reasons, JSON timing/nesting corner cases, binder metrics, statsd atoms, MDSS tracing marks, stats tables, and machine-id variants. Dependencies are extensive: diff-test harness utilities (`Path`, `DataPath`, `Metric`, `TextProto`, `Json`, `TraceInjector`) and many SQL helpers/files under the same directory. Integration role is the central cross-domain regression harness for parser behavior that does not fit narrower folders. Risk is high because this file locks many legacy behaviors, uses stringly-typed track names, and mixes parser correctness with metric outputs and metadata formatting. Study note: use it as the index of “core parser contracts,” then drill into the referenced helper files/fixtures.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_debug_annotation.py`
Single test for interned debug annotation string values in track-event protos. It sets up incremental state, interns an annotation name and string, emits a thread instant `track_event`, and checks `EXTRACT_ARG(..., 'debug.key')`. Integration role is coverage for interning resolution in debug annotations rather than general slice import. Risk: only string-value IID is tested; other annotation types are out of scope here.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_memory_counters.py`
Memory-counter-focused parsing suite. It tests NULL filtering semantics on `args.string_value`, row count stability for a large `memory_counters.pb`, global memory counters like `MemAvailable`, synthetic `ion_stat`, and slab-info counters with dimension args. Dependencies are the general counter schema plus `EXTRACT_ARG`, `cast_int!`, and helper SQL files. Integration role is validating imported memory counters beyond RSS-specific logic. Risk: row-count assertions are brittle to fixture regeneration, and string/null tests are about SQL semantics as much as parsing.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_rss_stats.py`
Wrapper test suite around the RSS synthetic fixtures. It verifies final process counter rows for mm-id, clone, reuse, legacy, exit-mm, and after-free scenarios. Dependencies are the fixture generators in sibling files plus `process_counter_track`/`process` joins. Integration role is the direct output contract for RSS attribution logic. Risk: assertions are intentionally narrow and can miss intermediate bad state so long as final rows match.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_sys_stats.py`
Tests parsing of `sys_stats` packets into counters. Covered domains are cpuidle residency with dimension args, thermal zones, GPU frequency, and multi-disk delta-derived counters including throughput, amounts, flush counts, and units. Integration role is ensuring periodic system stats produce structured `counter_track` rows with stable naming and dimensions. Risk: unit conversions and delta math are implicit and easy to regress, especially disk-stat rate calculations.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_traced_stats.py`
Tests trace-service statistics around packet loss and dropped incremental sequences. It synthesizes multiple `trusted_packet_sequence_id` streams with `previous_packet_dropped`, `first_packet_on_sequence`, and sequence flags, then verifies derived `stats` rows keyed by buffer index. Integration role is parser-side observability of transport loss. Risk: semantics are nontrivial because buffer mapping comes from `trace_stats.writer_stats`; missing or mismatched writer stats could change results.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/thread_counter_and_track_test.sql`
Simple helper query selecting timestamp, thread-counter-track name, value, and tid. It joins `counter`, `thread_counter_track`, and `thread`. Integration role is generic validation of thread-scoped counters and naming. Risk is negligible.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/thread_time_in_state_event.py`
Synthetic process-stats trace for time-in-state aggregation across little/big cores. It sets a fake device fingerprint and CPU frequency tables, then emits `process_stats` packets at 1s intervals with selective counter changes per pid. Integration role is testing derived thread/process time-in-state events and cluster-specific tracks; comments explain intended edge cases like missing packets and unchanged values. Risk: behavior depends on device-profile assumptions (`crosshatch`) and on delta calculation between sparse samples.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/trigger_metadata_test.sql`
Minimal query selecting `str_value` from `metadata` where `name = 'trace_trigger'`. Integration role is verifying which trigger name becomes canonical metadata when trigger packets are present. Risk is low, but it intentionally encodes “last/selected trigger” behavior without exposing timestamps.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/triggers_packets_test.sql`
Helper query for trigger-packet tests. It filters `slice` rows on the `"Trace Triggers"` track, then joins arg subsets for `producer_name` and `trusted_producer_uid` to emit timestamped trigger records. Integration role is validating trigger packets are represented as slices with expected args. Risk: it assumes arg keys are present exactly once per slice and that track naming is stable.

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/very_long_sched.py`
Synthetic trace with an extremely long sched slice, roughly one month by the numeric expression. It creates two processes, switches once at `ts=50`, then closes the run at a huge `end_ts`. Integration role is feeding the `android_trace_quality` metric for “sched slice too long” detection. Risk: the duration expression is opaque and easy to misread; it is intended to be absurdly large, not realistic.

## `sources/perfetto/test/trace_processor/diff_tests/parser/perf_text/tests.py`
Perf text-format parser smoke tests. Two cases load generic perf-as-text and simpleperf-as-text traces, include `stacks.cpu_profiling`, and inspect the first rows of `cpu_profiling_summary_tree` for symbol/mapping/count correctness. Integration role is format-import coverage for textual profiling exports into the shared stack-profile model. Risk: only summary-tree top rows are checked, so deeper calltree or sample-count issues may go undetected.

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_battery_stats.py`
Test suite for battery-stats tracing marks plus enabling system properties. It emits property packets like `debug.tracing.battery_stats.screen=1`, then matching `print` counters driving track values from 1 to 0. Dependencies are generic counter parsing and Android system property import. Integration role is ensuring battery-stats tracks are created with type `battery_stats` and seeded by properties. Risk: behavior depends on property names and on synthetic `C|pid|name|value` print parsing.

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_energy_breakdown.py`
Android energy-estimation breakdown tests. It checks track metadata (`dimension_arg_set_id` and `source_arg_set_id`) for consumer IDs/types/ordinals, counter event values, per-UID breakdown tracks, and machine-id propagation through `TraceInjector`. Integration role is validating specialized power-estimation tables use standard track/counter schemas with dimensions. Risk: strong dependence on arg-key naming such as `energy_consumer_id`, `consumer_type`, and `uid`.

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_entity_state_residency.py`
Tests entity state residency counters and the stdlib view over them. One query directly inspects `counter_track`/`counter`, the other includes `android.entity_state_residency` and reads normalized `entity_name`, `state_name`, and `state_time_since_boot`. Integration role is both parser and library coverage for state-residency data. Risk: unit conversion is implicit in the stdlib view (`1` -> `1_000_000_000` ns), so parser/library mismatches could be subtle.

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_linux_sysfs_power.py`
Linux sysfs battery-power parser tests. It validates basic battery counters, multi-battery naming, deriving charge from energy+voltage, suppressing invalid conversions when voltage is zero, and deriving power from current+voltage. Dependencies are `battery` proto packet parsing and generic `counters` view. Integration role is coverage for Linux battery telemetry ingestion and derived metrics. Risk: derived-value rounding is part of the contract here.

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_power_rails.py`
Comprehensive power-rails suite. It covers stdlib `android.power_rails`, counter naming/averaging, custom clock handling, timestamp sorting via embedded rail timestamps, well-known rail name normalization to friendly names, `session_uuid` disambiguation, metadata view generation, and multi-device/machine-id remote clock sync. Dependencies are `power_rails` proto parsing, counters/tracks, `EXTRACT_ARG`, and standard library modules. Integration role is the main contract for Android power rail ingestion. Risk is high: descriptor matching by `(session_uuid, index)`, timestamp precedence, and friendly-name normalization are easy places for regressions.

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_voltage_and_scaling.py`
Power-related suite for DVFS metrics, wakelock slices, suspend/resume latency slices, and suspend-period aggregation into the `android_batt` metric. Dependencies are metric outputs plus generic `slice`/`track` querying on synthetic/textproto fixtures. Integration role is a mixed parser+metric regression surface for power-state analysis. Risk: several tests validate derived higher-level interpretations, so parser changes may fail metrics indirectly rather than via raw rows.
