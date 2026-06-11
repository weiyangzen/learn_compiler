## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/latency_cujs_state_trace.py`
Purpose: synthetic trace generator for SystemUI latency-CUJ state classification tests.

- Defines `SYSUI_PID=5000` and `SYSUI_UI_TID=5020`, builds a minimal trace via `synth_common.create_trace()`, package metadata, process/thread rows, and one ftrace packet.
- Emits three async atrace slices on the UI thread: `L<CUJ_COMPLETED>`, `L<CUJ_CANCELED>`, `L<CUJ_TIMEOUT>`. Cancellation and timeout are encoded by `add_atrace_instant_for_track(... buf="cancel"/"timeout")` on the matching track name.
- Dependency surface is tiny: `synth_common` for trace construction and `sys.stdout.buffer.write(...)` for serialized protobuf output.
- Integration role: used by `sysui_cujs_test.py` to validate how `android.cujs.sysui_cujs` derives `state` from atrace naming plus instant markers.
- Risks: test semantics are encoded in string literals and track-name matching; any stdlib parser rename or marker-format change will silently break expected state mapping.
- Study note: this file documents the minimal event pattern needed for latency CUJ state extraction.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/memory.py`
Purpose: diff-test suite for Android memory stdlib modules.

- `AndroidMemory(TestSuite)` exercises `android.memory.lmk`, `android.memory.process`, and `android.memory.dmabuf`.
- LMK tests synthesize `oom_score_adj_update` plus atrace `print` records such as `B|...|lmk,...`, `N|...|lowmemorykiller|...`, and `C|...|kill_one_process|...` to verify `android_lmk_events` timestamp selection, PID/process lookup, OOM score capture, and `kill_reason` derivation.
- `test_memory_oom_score_with_rss_and_swap_per_process` uses a real trace to validate the joined OOM-adjustment/memory view `memory_oom_score_with_rss_and_swap_per_process`, including rss/swap denormalized columns.
- DMA-BUF tests synthesize `dma_heap_stat` and some binder traffic. `android_dmabuf_allocs` checks raw alloc/free attribution; `android_memory_cumulative_dmabuf` checks cumulative per-thread/process accounting over time.
- Dependencies: Perfetto diff-test harness types (`DataPath`, `TextProto`, `Csv`, `DiffTestBlueprint`, `TestSuite`) and stdlib SQL modules loaded with `INCLUDE PERFETTO MODULE ...`.
- Integration role: guards parser behavior across legacy and current LMK encodings, and validates cross-table joins for memory attribution modules.
- Risks: many expectations depend on exact parser heuristics for binder-assisted attribution and legacy atrace strings; these tests are brittle to legitimate schema/name changes.
- Study note: the LMK cases are a useful map of supported Android low-memory event encodings.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/network_packets.py`
Purpose: unit-style SQL tests for Android network packet uptime helper macros/functions.

- `AndroidNetworkPackets(TestSuite)` tests `android.network_packets` using inline `WITH TestData(...) AS (VALUES ...)` instead of trace data.
- `android_network_uptime_spans!(TestData, (iface), 10)` validates span coalescing by interface with a 10-unit gap threshold and aggregation of `packet_count` and `packet_length`.
- `android_network_uptime_cost!(...)` validates per-row attribution of “uptime cost” back onto source IDs.
- Dependencies are only the diff-test harness and the stdlib SQL module.
- Integration role: catches regressions in macro logic without needing parser input.
- Risks: semantics of the gap threshold and overlap handling are only implied by expected output, so future readers need the SQL module for full intent.
- Study note: this file is effectively executable specification for the packet-span aggregation API shape.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/startups_tests.py`
Purpose: regression coverage for Android startup and startup-display stdlib modules across SDK eras.

- `Startups(TestSuite)` exercises `android.startup.startups`, `android.startup.time_to_display`, and `android.startup.startup_breakdowns`.
- Uses paired traces for API 31 and pre-29 (`maxsdk28`) behavior to validate `startup_type` classification (`hot`, `warm`, `cold`, or `NULL` when unavailable).
- Time-to-display tests validate `android_startup_time_to_display` output columns including TTID/TTFD frame IDs and associated `upid`.
- `test_android_startup_breakdown` checks opinionated duration grouping by `reason` from `android_startup_opinionated_breakdown`.
- Dependencies: mostly `DataPath` traces and SQL module includes.
- Integration role: protects version-specific startup heuristics and frame-to-startup joins.
- Risks: trace-derived IDs and exact duration buckets are sensitive to upstream module tuning; failures may reflect heuristic changes rather than parser bugs.
- Study note: the split between “startup rows”, “time to display”, and “breakdowns” mirrors the module layering.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/sysui_cujs_test.py`
Purpose: diff tests for SystemUI CUJ stdlib views.

- `SystemUICujs(TestSuite)` validates `android_sysui_jank_cujs` and `android_sysui_latency_cujs` from `android.cujs.sysui_cujs`.
- First two tests reuse an existing metric trace script and assert full row shapes, including process identity, slice metadata, state, UI thread, layer, and vsync bounds for jank CUJs.
- `test_android_sysui_latency_cujs_state` uses the local synthetic trace generator `latency_cujs_state_trace.py` to verify string-state mapping: `completed`, `canceled`, `timeout`.
- Dependencies: harness `Path`, CSV outputs, and the adjacent trace generator.
- Integration role: ties together synthetic input generation and stdlib view expectations for both jank-style (`J<...>`) and latency-style (`L<...>`) CUJs.
- Risks: heavy coupling to exact slice naming conventions and synthetic trace layout.
- Study note: this file clarifies that state inference for latency CUJs is tested independently from richer jank CUJ extraction.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/tests.py`
Purpose: broad Android stdlib regression suite covering many modules and helper functions.

- `AndroidStdlib(TestSuite)` is the main omnibus suite. It validates modules for battery stats, ANRs, binder, slices normalization, monitor contention, thread churn, F2FS IO, DVFS, app process starts, garbage collection, input, job scheduler, freezer, services, OOM adjuster, broadcasts, binder breakdowns, charging/job states, kernel wakelocks, device naming, suspend state, profiling-manager startup, and package lookup.
- Important patterns:
  - Synthetic `TextProto` traces encode parser contracts directly, e.g. battery stats `print` syntax, `clock_set_rate`, suspend events, package lists.
  - Large `DataPath(...)` traces validate full-stack joins and metrics on realistic data.
  - Many tests assert denormalized “reporting views” such as `android_binder_txns`, `android_input_events`, `android_job_scheduler_states`, `android_service_bindings`, and `android_garbage_collection_events`.
  - Several regression tests lock down edge cases: startup duration `-1`, multi-machine suspend/device handling, invalid vs valid OOM ranges for binder graph generation.
- Dependencies: extensive use of `DiffTestBlueprint`, `Csv`, `BinaryProto`, `PrintProfileProto`, real traces, and many stdlib `INCLUDE PERFETTO MODULE ...` statements.
- Integration role: this is the core compatibility net for Android-oriented Perfetto stdlib modules and dynamic graph/profile-producing SQL functions.
- Risks: file is dense and brittle. Exact durations, IDs, and stringified enum names make failures noisy after intended module improvements. One visible query in `test_garbage_collection` appears to omit a comma before `gc_ts`, so correctness there depends on actual parser acceptance in the underlying source context.
- Study note: read by module family, not top-to-bottom; each test method is a compact example of the input event grammar expected by a specific SQL module.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_scroll_check.py`
Purpose: synthetic Chrome scroll trace generator for scroll-related stdlib tests.

- Builds a trace with `synth_common.create_trace()` and delegates event emission to `ChromeScrollHelper`.
- Generates four gestures: a normal scroll, a second scroll, a third overlapping scroll, and a fourth scroll missing `GestureScrollEnd`.
- Imports `ms_to_ns` but does not use it directly; timing conversion is handled by the helper.
- Integration role: provides deterministic event sequences to test scroll grouping logic, overlap handling, and incomplete-gesture behavior.
- Risks: semantics depend entirely on `gesture_scroll_id` sequencing and emitted event order.
- Study note: missing end events and overlap are intentional edge cases.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_scroll_helper.py`
Purpose: small helper for emitting synthetic Chrome `EventLatency`-style scroll slices.

- Defines `ChromeScrollHelper` with mutable `id` and `gesture_id` counters.
- `begin`, `update`, and `end` wrap `trace.add_input_latency_event_slice(...)` with Chrome names `GestureScrollBegin`, `GestureScrollUpdate`, `GestureScrollEnd`.
- `update` exposes `gets_to_gpu=True` and always sets `is_coalesced=False`; `end` increments `gesture_id` after emission.
- Dependency: `synth_common.ms_to_ns` and a trace object implementing `add_input_latency_event_slice`.
- Integration role: shared utility for Chrome synthetic traces so tests can vary gesture shapes without duplicating slice-construction details.
- Risks: module-level `trace = synth_common.create_trace()` is unused noise; if copied elsewhere it could confuse readers.
- Study note: IDs increment per slice, while `gesture_id` increments per completed gesture.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_stdlib_testsuites.py`
Purpose: registry of Chrome stdlib diff-test suites.

- Imports `ChromeStdlib`, `ChromeScrollJankStdlib`, `ChromeInteractions`, and `ChromeJetStream3Stdlib`.
- Exposes `CHROME_STDLIB_TESTSUITES` list in a stable order for reuse across Chromium and Perfetto repos.
- Integration role: decouples test discovery from suite definitions and keeps both repos aligned on the same suite set.
- Risks: ordering can matter if external runners depend on it; adding/removing suites here affects cross-repo parity.
- Study note: no logic beyond aggregation.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests.py`
Purpose: main Chrome stdlib regression suite outside scroll-jank-specialized coverage.

- `ChromeStdlib(TestSuite)` tests modules for `chrome.tasks`, `chrome.histograms`, `chrome.speedometer`, `chrome.loadline_2`, and `chrome.graphics_pipeline`.
- Task tests validate task-name normalization and task-type classification, including custom navigation naming for `FrameHost::*`.
- Histogram and benchmark tests validate aggregate SQL helpers like `chrome_speedometer_score()`, `chrome_speedometer_renderer_main_utid()`, and benchmark iteration/materialized views.
- Graphics pipeline tests validate surface/display frame step extraction and relationships such as `chrome_surface_frame_id_to_first_display_id` and `chrome_graphics_pipeline_inputs_to_surface_frames`.
- Dependencies: real trace files dominate; outputs are mostly CSV or path-based golden files.
- Integration role: verifies Chrome-specific derived tables and scalar SQL functions on production traces.
- Risks: benchmark scores and frame IDs are high-sensitivity goldens; legitimate parser or metric adjustments can require widespread output updates.
- Study note: this file focuses on higher-level Chrome workloads and frame pipelines, while scroll-specific causality lives in `tests_scroll_jank.py`.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_chrome_interactions.py`
Purpose: focused validation of page-load interaction metrics.

- `ChromeInteractions(TestSuite)` contains a single test over `chrome.page_loads`.
- Verifies navigation-level rows with `navigation_id`, start timestamp, FCP/LCP durations and timestamps, and `browser_upid`.
- Includes a case where `lcp`/`lcp_ts` are `NULL`, so absent milestones are part of expected behavior.
- Integration role: narrow golden for page-load milestone extraction.
- Risks: small suite footprint means less coverage breadth, but also easy detection of regressions in page-load view semantics.
- Study note: useful starter file for understanding the `chrome_page_loads` schema.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_jetstream_3.py`
Purpose: regression suite for the JetStream 3 benchmark module.

- `ChromeJetStream3Stdlib(TestSuite)` tests `chrome.jetstream_3`.
- `test_jetstream_3_measure` validates normalized benchmark rows: `name`, `top_level_name`, `iteration`, `subtest`, `dur`.
- `test_jetstream_3_score` validates per-top-level benchmark scores, and `test_jetstream_3_total_score` checks aggregate `chrome_jetstream_3_score()`.
- Dependencies: one real gzipped trace and standard diff-test harness types; several imported symbols (`Path`, `Metric`, `Json`, `TextProto`) are unused here.
- Integration role: locks down score computation and event-to-benchmark extraction for a newly added benchmark family.
- Risks: file header says 2026, which stands out from neighboring files and may reflect future-dated metadata rather than logic; unused imports suggest light hygiene drift.
- Study note: benchmark score formatting precision is part of the contract.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_scroll_jank.py`
Purpose: comprehensive regression suite for Chrome scroll, input, graphics-pipeline, and jank-tagging stdlib modules.

- `ChromeScrollJankStdlib(TestSuite)` covers modules such as `chrome.scroll_jank.scroll_jank_v3`, `chrome.chrome_scrolls`, `chrome.scroll_jank.scroll_offsets`, `chrome.scroll_jank.predictor_error`, `chrome.input`, `chrome.graphics_pipeline`, `chrome.android_input`, `chrome.scroll_jank_v4`, and `chrome.scroll_jank_tagging`.
- Major coverage areas:
  - Janky frame identification and percentages.
  - Scroll interval extraction and scroll stats.
  - Input-to-frame lineage: coalesced inputs, touch-move to scroll-update mapping, update refs, browser/compositor/viz pipeline timing views.
  - Event-latency materialization with presentation-related timestamps and jank flags.
  - Android input reader/dispatcher enrichment when atrace categories are present.
  - v4 frame model and tag generation for janky frames.
- Dependencies: many version-specific trace files (`m128`, `m131`, `m132`, `m133beta`, `m144`) reflect evolving Chrome instrumentation schemas.
- Integration role: this is the primary compatibility net for Chrome scrolling and presentation analysis SQL, including multi-stage joins across browser, compositor, viz, GPU, and Android input subsystems.
- Risks: extremely brittle goldens with many timestamps, slice IDs, and version-conditioned semantics. Comments indicate intentional temporary dual coverage during Chrome rollouts.
- Study note: the file doubles as documentation of the layered data model: raw event latencies -> scroll update refs -> input pipeline -> frame pipeline -> frame info -> jank classification/tagging.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/counters/tests.py`
Purpose: tests for generic counter-interval helper logic.

- `StdlibCounterIntervals(TestSuite)` validates `counters.intervals`, specifically `counter_leading_intervals!(data)`.
- Uses inline SQL `VALUES` tables to test interval generation, `dur`, `next_value`, and `delta_value` behavior across multiple tracks and repeated values.
- `test_intervals_counter_leading_zero_deltas` is an edge-case regression around collapsing or preserving zero-delta segments.
- Dependencies: one dummy trace file establishes a timeline ceiling; logic is mostly pure SQL.
- Integration role: verifies reusable intervalization macros used by higher-level modules.
- Risks: the terminal interval duration depends on trace end, so any harness-level change to synthetic-trace span could affect expected long tail durations.
- Study note: useful minimal reference for how Perfetto counter interval macros treat equal consecutive values.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/connected_flow_data.json`
Purpose: synthetic JSON trace for dynamic flow-table tests.

- Contains Chrome trace-event format with metadata plus `ipc` slices using `bind_id`, `flow_in`, and `flow_out`.
- Models three patterns:
  - Simple direct flow (`0x401`).
  - One-to-many fanout (`0x403`).
  - Multi-hop chain with an embedded secondary flow (`0x402` plus `0x404`).
- Important fields are `pid`, `tid`, `ts`, `dur`, `name`, and flow markers; all slices live in one process with different threads.
- Integration role: input fixture for SQL functions that traverse directly connected, following, and preceding flows.
- Risks: semantics depend on trace-event importer preserving flow edges from `bind_id` and flags exactly.
- Study note: names like `Flow1_Slice1a`/`1b` and `Flow2_Slice2a` intentionally distinguish branching from chained continuation.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/connected_flow_test.sql`
Purpose: SQL golden query for validating flow traversal dynamic tables.

- Runs three queries over every `slice`: `DIRECTLY_CONNECTED_FLOW(s.id)`, `FOLLOWING_FLOW(s.id)`, and `PRECEDING_FLOW(s.id)`.
- Joins returned IDs back to `slice` twice to expose human-readable `start_name` and `end_name`.
- Combines results with `UNION` and orders by `type`, current slice name, and connected slice names.
- Integration role: converts low-level dynamic-table outputs into a deterministic textual comparison surface.
- Risks: assumes the dynamic tables return `slice_out` and `slice_in` columns with stable semantics.
- Study note: this query is the clearest visible contract for those three flow traversal helpers.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/tests.py`
Purpose: regression suite for dynamic tables and utility SQL functions.

- `DynamicTables(TestSuite)` covers ancestor/descendant slice tables, stack-aware slice traversal, flow traversal, annotated perf callstacks, and time-conversion helpers (`ABS_TIME_STR`, `TO_REALTIME`, `TO_MONOTONIC`, `TO_TIMECODE`).
- Several descendant-slice regression tests pin subtle boundary behavior:
  - adjacent stacks at identical timestamps should not cross-connect,
  - instant child slices at a parent/uncle boundary should stay attached to the real parent,
  - parent boundary instants should still count as descendants when `parent_id` confirms it.
- Uses both file-backed fixtures and inline `TextProto` traces with explicit `track_descriptor` and `track_event` begin/end/instant events.
- Integration role: validates core query-time dynamic tables that other modules may rely on for hierarchy and clock conversion.
- Risks: boundary semantics are subtle and parser-dependent; these tests are strong signals for correctness but require careful reading of timestamp inclusivity rules.
- Study note: the regression trio around `descendant_slice` is the most important part of this file for understanding slice hierarchy semantics.
