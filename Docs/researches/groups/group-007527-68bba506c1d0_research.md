## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pixel/camera.sql`
- Purpose: Pixel camera-specific analysis tables. Key symbols: `pixel_camera_frames` parses `thread_slice.name` into `node`/`port_group`/`frame_number`/`cam_id`; `_rss_gca`, `_rss_camera_hal`, `_rss_cameraserver`, `_dma_span`, and `pixel_camera_memory_span` build memory/DMA timelines via `SPAN_OUTER_JOIN`. Deps: `counters.global_tracks`, `linux.memory.process`, `slices.with_context`, `thread_slice`, process/memory tables, counter tables. Integration: reusable stdlib layer for camera performance studies. Risks/study notes: frame parsing hardcodes `cam*_*:* (frame *)`; process selection uses `GLOB` + `LIMIT 1`, so naming drift or multiple matching processes can misattribute RSS.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pkvm/BUILD.gn`
- Declares `perfetto_sql_source_set("pkvm")` with only `hypervisor.sql`. Integration is purely build-time exposure through `perfetto_sql.gni`; main risk is source-list drift if new pKVM SQL files appear but are not added here.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pkvm/hypervisor.sql`
- Purpose: expose CPU hypervisor-entry slices as `pkvm_hypervisor_events`. Key fields come from `slice`, `cpu_track`, and `extract_arg(..., 'hyp_enter_reason')`; filtering is `slice.category = 'pkvm_hyp'`. Integration: normalizes pKVM tracepoints into a typed view for downstream metrics. Risk/study note: coverage depends on category naming and optional arg presence; unknown reasons become `NULL`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/BUILD.gn`
- Defines umbrella source set `prelude` with no direct sources and deps on `after_eof` and `before_eof`. Its role is load-order/configuration glue; risk is conceptual, not runtime: consumers must understand that useful content lives in dependency source sets.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/BUILD.gn`
- Registers the post-EOF prelude modules (`casts.sql`, `core.sql`, `counters.sql`, `cpu_scheduling.sql`, `events.sql`, `gpu.sql`, `memory.sql`, `slices.sql`, `tracks.sql`, `views.sql`). Integration: central bundle of common typed wrappers/macros loaded after built-in EOF handling. Risk: missing a file here silently drops public surface.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/casts.sql`
- Purpose: tiny casting macro layer. Symbols: `cast_int`, `cast_double`, `cast_string`, all returning `CAST(... AS INT/REAL/TEXT)`. Integration: widely reused helper macros that keep Perfetto SQL call sites uniform. Risk/study note: comments show formatting sensitivity around `TEXT` vs `STRING`; behavior is straightforward but parser/formatter interactions matter.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/core.sql`
- Purpose: expose trace-global basics. `trace_metrics` wraps `_trace_metrics`; `trace_bounds` wraps `_trace_bounds` and comments steer users toward `trace_start()`/`trace_end()`. Integration: foundational read-only views for metrics discovery and trace boundary introspection. Risk: values are parser-populated elsewhere, so this file is only interface, not logic.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/counters.sql`
- Purpose: typed counter-track taxonomy plus legacy alias `counters`. Important symbols: `counter_track`, `cpu_counter_track`, `gpu_counter_track`, `process_counter_track`, `thread_counter_track`, `perf_counter_track`; most derive dimensions from `args`/`extract_arg`. Integration: normalizes generic `__intrinsic_track` counter rows into join-friendly typed tables. Risks/study notes: track typing depends on dimension keys like `cpu`/`upid`/`utid`; `counters` preserves legacy `name`/`unit`, so consumers may accidentally rely on deprecated columns.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/cpu_scheduling.sql`
- Purpose: typed CPU/scheduler surface. Symbols: `cpu`, `cpu_available_frequencies`, `sched`, alias `sched_slice`, and `thread_state`; all wrap intrinsic tables with host/multi-machine-friendly `cpu`/`ucpu` columns. Integration: core scheduling substrate used heavily by `sched/*`, `slices/*`, and viz modules. Risks: some legacy columns remain (`ts_end`); correctness depends on intrinsic scheduling import semantics.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/events.sql`
- Purpose: expose ftrace, graphics frame, GPU, and frame-timeline events. Key views/tables: `ftrace_event`, deprecated alias `raw`, `frame_slice`, `gpu_slice`, `expected_frame_timeline_slice`, `actual_frame_timeline_slice`; heavy use of `extract_arg` and `process_track`. Integration: typed event projections for Android graphics/UI analysis. Risks: many columns are arg-derived and nullable; this file encodes track-type strings like `graphics_frame_event` and `android_actual_frame_timeline`, so upstream naming changes break coverage.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/gpu.sql`
- Purpose: typed `gpu` view over `__intrinsic_gpu`. Important columns: `ugpu`, vendor/model/architecture/uuid/PCI BDF, `machine_id`, `arg_set_id`. Integration: canonical GPU identity table for joins from GPU counters/events. Risk: only rows with non-null `gpu` are exposed; remote-machine semantics require preferring `ugpu`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/memory.sql`
- Purpose: expose heap graph and memory snapshot structures. Symbols include `heap_graph_class/object/object_data/reference/primitive`, `memory_snapshot`, `process_memory_snapshot`, `memory_snapshot_node`, and `memory_snapshot_edge`. Integration: thin typed wrappers around intrinsic heap/memory-profiler data, enabling downstream graph or snapshot analysis. Risks/study notes: most semantics live in producer/intrinsic code; nullable linkage fields (`object_data_id`, `parent_node_id`, etc.) are expected and must be handled carefully.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/slices.sql`
- Purpose: helper function `slice_is_ancestor`. It checks same-track nesting by comparing `track_id`, `depth`, `ts`, and end times, with explicit support for open-ended `dur = -1`. Integration: small but reusable slice-tree predicate. Risk: purely interval/depth-based, so it assumes well-formed nesting in `slice`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/tracks.sql`
- Purpose: canonical track surface plus typed `thread_track`, `process_track`, `cpu_track`, and deprecated `gpu_track`. Integration: turns generic `__intrinsic_track` rows into join-friendly categories used throughout the stdlib. Risks/study notes: typed tables infer association through `args` keys and `event_type = 'slice'`; `gpu_track` is explicitly inconsistent/deprecated and should not be treated as a stable abstraction.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/views.sql`
- Purpose: bulk public prelude over intrinsic tables. Important symbols: `counter`, `slice`/`slices`/`instant`, `thread`, `process`, `args`, `perf_session`, Android logs/dumpstate/package tables, profiling tables, `machine`, `clock_snapshot`, SurfaceFlinger/WM/protolog views, and `_trace_import_logs`. Integration: this is the main typed SQL facade over trace-processor internals. Risks: many views are direct pass-throughs, some are explicitly experimental/private-ish, and `_trace_import_logs` depends on `stats` already existing and severity-name materialization being correct.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/BUILD.gn`
- Registers pre-EOF prelude sources: `functions.sql`, `metadata.sql`, `stats.sql`, `tables.sql`, `trace_bounds.sql`, `views.sql`. Integration: establishes built-ins that other modules assume exist early. Risk: ordering matters conceptually because later modules build on these wrappers/tables.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/functions.sql`
- Purpose: SQL surface for intrinsic scalar functions. Symbols include regex/base64/demangle/time-conversion/math helpers, all `DELEGATES TO __intrinsic_*`. Integration: makes engine-provided behavior callable from Perfetto SQL modules. Risk/study note: behavior, edge cases, and performance are C++-defined; this file adds naming/docs, not implementation logic.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/metadata.sql`
- Purpose: expose raw metadata rows as `metadata`. Important columns: `name`, `key_type`, typed values, `machine_id`, `trace_id`. Integration: base table for later trace-info and viz summary modules. Risk: this is raw multi-scope metadata, so downstream code must choose scope carefully rather than assume uniqueness per `name`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/stats.sql`
- Purpose: expose parser/import diagnostic stats as `stats`. Important fields: `name`, numeric `key`, `idx`, `severity`, `source`, `value`, `description`, plus trace/machine scoping. Integration: feeds trace import logs and traced latency tables. Risk: same stat name can appear with multiple scopes and indexes; callers must group correctly.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/tables.sql`
- Purpose: declares mutable table `_trace_metrics(name STRING)`. Integration: later wrapped by `trace_metrics`; parser/runtime evidently populate it elsewhere. Risk: no logic here, but consumers should treat it as engine-managed state, not user data.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/trace_bounds.sql`
- Purpose: defines `_trace_bounds` storage and convenience functions `trace_start()`, `trace_end()`, `trace_dur()`. Integration: foundational time-bound helpers used broadly, including camera DMA span logic. Risk: `_trace_bounds` initial value is `0/0` until runtime population, so premature reads would be meaningless.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/views.sql`
- Purpose: exposes `perf_sample` over `__intrinsic_perf_sample`. Integration: minimal prelude needed before richer profiling modules; later `stacks.cpu_profiling` unions this with other profilers. Risk: thin wrapper only; sampling semantics and unwind errors come from intrinsic import.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/proto_path/BUILD.gn`
- Declares `perfetto_sql_source_set("proto_path")` with `proto_path.sql`. Integration is build-only; risk is source-list drift.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/proto_path/proto_path.sql`
- Purpose: convert `experimental_proto_path` rows into stack-encoded `BYTES`. Symbols: `_proto_path_to_frame` and `_proto_path_to_stack`, using `cat_stacks`, `extract_arg`, and recursive CTE traversal via `parent_id`. Integration: utility for proto-path inspection/visualization. Risk/study note: the recursive CTE calls `experimental_proto_path_to_frame(...)` while the file defines `_proto_path_to_frame(...)`; unless another symbol exists, that naming mismatch is a likely sharp edge.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/BUILD.gn`
- Registers scheduling-analysis modules (`latency.sql`, `runnable.sql`, `states.sql`, `thread_executing_span*.sql`, `thread_level_parallelism.sql`, `thread_state_flattened.sql`, `time_in_state.sql`, `with_context.sql`). Integration: one build bundle for higher-level scheduler analysis. Risk: omissions here hide otherwise valid SQL modules.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/latency.sql`
- Purpose: compute runnable latency for each running interval. Symbols: `_sched_with_thread_state_join` matches `sched` to `thread_state` on `(utid, ts, dur)`; `sched_latency_for_running_interval` joins to `sched_previous_runnable_on_thread`. Integration: scheduler latency metric layer on top of prelude + `sched.runnable`. Risk: exact timestamp/duration equality between `sched` and `thread_state` is assumed.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/runnable.sql`
- Purpose: map each `Running` `thread_state` to prior runnable states. Key table `sched_previous_runnable_on_thread` uses windowed `max(id)` over per-`utid` ordered states, distinguishing any runnable vs runnable with valid non-IRQ waker. Integration: helper for latency/wakeup analyses. Risks/study notes: relies on `id` order being chronology within a thread and drops `dur = -1` rows.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/states.sql`
- Purpose: state-name pretty-printers. Symbols: `sched_state_to_human_readable_string` and `sched_state_io_to_human_readable_string`. Integration: presentation helper for scheduler analytics/UI. Risk: mapping is static and intentionally incomplete for niche/complex states.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_executing_span.sql`
- Purpose: build wakeup/execution-span graph and critical-path machinery. Important symbols: `_runnable_state`, `_is_fuchsia`, `_is_runnable_state` macro, `_wakeup`, `_wakeup_map`, `_wakeup_graph`, `_intervals_to_roots`, `_critical_path_*`, `_thread_executing_span_critical_path`; deps include `intervals.overlap`, `intervals.intersect`, `metadata`, intrinsic critical-path walkers. Integration: central advanced scheduler-causality engine. Risks/study notes: heavy/complex; older Android traces lack reliable IRQ context; many steps assume finite durations and consistent state transitions.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_executing_span_with_slice.sql`
- Purpose: enrich critical-path spans with thread-state and slice stacks, then emit stack or pprof views. Key symbols: `_critical_path_all`, `_span_thread_state_slice`, `_critical_path_stack`, `_thread_executing_span_critical_path_stack`, `_critical_path_graph`; deps on `slices.flat_slices`, `sched.thread_executing_span`, `intervals.intersect`. Integration: debugging/viz layer for causal scheduling analysis. Risks: many materialized/span-join cross products can be expensive; slice names are deferred intentionally to reduce blow-up.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_level_parallelism.sql`
- Purpose: timeline counters for runnable threads, uninterruptible sleepers, and active CPUs. Symbols: `sched_runnable_thread_count`, `sched_uninterruptible_sleep_thread_count`, `sched_active_cpu_count`, all using `intervals_overlap_count!`. Integration: coarse-grained scheduling pressure metrics. Risk: active CPU count excludes idle threads by joining `thread.is_idle`; accuracy depends on idle-thread identification.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/thread_state_flattened.sql`
- Purpose: join flattened slices with `thread_state` and provide raw/aggregated per-slice state breakdowns. Symbols: `__span_joined_thread`, `_get_flattened_thread_state`, `_get_flattened_thread_state_aggregated`; deps on `slices.flat_slices`. Integration: bridges slice-centric and scheduler-centric analysis. Risks: functions assume a single “interesting” slice/track selection and use span joins, so broad queries can be costly.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/time_in_state.sql`
- Purpose: aggregate time-in-state by thread, interval, and CPU. Symbols: `sched_time_in_state_for_thread`, `_case_for_state`, `sched_percentage_of_time_in_state`, interval-scoped functions for thread and CPU. Integration: reusable scheduler-summary layer used directly or by slice modules. Risks/study notes: interval functions are explicitly slow for many intervals; percentages are integer-truncated.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/sched/with_context.sql`
- Purpose: human-friendly `sched_with_thread_process` view joining `sched` to `thread`/`process`. Integration: convenience projection for scheduler consumers that need names without repeating joins. Risk: process join is left-join, so kernel or orphan threads can have null process fields.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/BUILD.gn`
- Registers slice-analysis modules (`cpu_time.sql`, `flat_slices.sql`, `flow.sql`, `hierarchy.sql`, `self_dur.sql`, `stack.sql`, `time_in_state.sql`, `with_context.sql`). Integration: build bundle for slice-centric helpers. Risk: source-list maintenance only.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/cpu_time.sql`
- Purpose: compute CPU runtime and CPU cycles per thread slice. Symbols: `thread_slice_cpu_time` intersects `thread_slice` with `sched`; `thread_slice_cpu_cycles` exposes `cpu_cycles_per_thread_slice` from `linux.cpu.utilization.slice`. Integration: slice-level performance accounting. Risks: requires scheduling/frequency data; slices with partial frequency coverage can yield null cycles.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/flat_slices.sql`
- Purpose: materialize `_slice_flattened`, a non-nested projection where the deepest active slice owns each interval. Deps: `slices.with_context`, `intervals.overlap`, `ancestor_slice`, `_intervals_flatten!`, `_intervals_merge_root_and_children!`; indexes on `slice_id` and `ts` support downstream joins. Integration: core utility for self-time and thread-state joins. Risks/study notes: only intervals covered by slices are emitted; correctness assumes properly nested slice trees.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/flow.sql`
- Purpose: reachability over slice flow edges. Symbol `_slice_following_flow(source_table)` wraps `graph_reachable_weight_bounded_dfs` on `flow(slice_out -> slice_in)`. Integration: efficient alternative to ad hoc following-flow traversal. Risk: only zero-weight DFS reachability is modeled here; semantics depend entirely on `flow` table quality.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/hierarchy.sql`
- Purpose: hierarchy helpers around slice trees. Symbols: `_slice_ancestor_and_self`, `_slice_descendant_and_self`, and `_slice_remove_nulls_and_reparent` macro. Integration: generic utilities reused by stack and viz code. Risks: reparenting logic only preserves closest surviving ancestor based on visible subset; depth recomputation is limited to filtered context.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/self_dur.sql`
- Purpose: compute `slice_self_dur` by subtracting summed child durations from each slice duration, using helper `_slice_children_dur`. Integration: simple self-time metric for flamegraphs/summary analysis. Risk: assumes child durations sum cleanly within parent duration, which is valid only if slice nesting is well-formed.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/stack.sql`
- Purpose: derive stack fingerprints and query slices by stack. Symbols: `slice_with_stack_id`, `ancestor_slice_by_stack`, `descendant_slice_by_stack`; hashing uses names/categories of `_slice_ancestor_and_self`. Integration: SQL-level replacement for prior C++ stack-id support. Risks/study notes: computed on demand and may be slower; hash collisions are possible; stack identity ignores fields other than `category`/`name`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/time_in_state.sql`
- Purpose: per-thread-slice scheduler-state breakdown. Table `thread_slice_time_in_state` intersects `thread_slice` with `thread_state`, grouping by `(slice, state, io_wait, blocked_function)`. Integration: slice-centric wrapper over scheduler data. Risk: requires scheduling data and finite durations.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/with_context.sql`
- Purpose: context-rich slice views. Symbols: `thread_slice`, `process_slice`, `thread_or_process_slice`; joins slice rows to thread/process tracks and entities. Integration: foundational convenience layer for many higher-level slice/viz modules. Risks: `thread_or_process_slice` uses `UNION ALL`, so callers must know whether they want only thread slices or both thread/process slices.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stack_trace/BUILD.gn`
- Declares `perfetto_sql_source_set("stack_trace")` with `jit.sql`. Integration is build registration only; risk is source-list drift.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stack_trace/jit.sql`
- Purpose: expose JIT code/frame mappings. Symbols: private views `_jit_code` and `_jit_frame`; `_jit_code` decodes `native_code_base64` and carries estimated lifetime boundaries. Integration: low-level substrate later reused by V8 JIT tables. Risk/study note: comments flag these as not yet public; delete time is explicitly an estimate, not exact.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stacks/BUILD.gn`
- Registers stack-analysis modules `cpu_profiling.sql` and `symbolization_candidates.sql`. Integration: build grouping for profiling stack utilities. Risk: none beyond build registration.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stacks/cpu_profiling.sql`
- Purpose: unify CPU profiling samples and summarize callstack trees. Symbols: `cpu_profiling_samples` unions `perf_sample`, `instruments_sample`, and `cpu_profile_stack_sample`; `_cpu_profiling_self_callsites`; `cpu_profiling_summary_tree` uses callstack helper macros from `callstacks.stack_profile`. Integration: common profiling view across multiple profilers. Risks: sample IDs are synthetic row numbers; data completeness depends on available `callsite_id`/`utid`/`ucpu`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stacks/symbolization_candidates.sql`
- Purpose: find unsymbolized `(module, build_id, rel_pc)` frames per process. Symbols: `_to_breakpad_module` for Chrome/WebView build-id conversion and `_stacks_symbolization_candidates`; deps include `stacks.cpu_profiling`, `heap_profile_allocation`, stack-profile tables. Integration: supports offline/next-step symbolization tooling. Risks/study notes: only considers frames with non-empty `build_id`; Breakpad conversion is path-pattern based and Chrome-specific.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/gpu/BUILD.gn`
- Declares `perfetto_sql_source_set("gpu")` with `context.sql`. Integration: build exposure for newer std GPU helpers. Risk: source-list maintenance only.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/gpu/context.sql`
- Purpose: expose `gpu_context`, mapping graphics `context_id` to `pid` and API. Integration: typed wrapper over `__intrinsic_gpu_context`, useful for joining GPU render-stage events back to process/API origin. Risk: scope is limited to contexts interned from GPU render-stage packets.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/metasql/BUILD.gn`
- Declares `perfetto_sql_source_set("metasql")` with `unparenthesize.sql`. Integration: build-only utility module. Risk: none beyond registration.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/metasql/unparenthesize.sql`
- Purpose: token-level macro utility to strip parentheses from an expression list. Symbols: helper `__unparenthesize_identity` and `metasql_unparenthesize_exprlist`, implemented via `__intrinsic_token_apply!`. Integration: used by metaprogramming-heavy SQL like flamegraph grouping macros. Risk/study note: purely compile-time/token manipulation; misuse can create hard-to-debug SQL expansion issues.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/traceinfo/BUILD.gn`
- Registers `metadata_for_primary_scope.sql` and `trace.sql` as `traceinfo`. Integration: build bundle for trace-scope metadata helpers. Risk: source-list maintenance only.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/traceinfo/metadata_for_primary_scope.sql`
- Purpose: materialize `_metadata_for_primary_scope`, picking one preferred metadata row per `name`. Implementation uses `row_number()` ordered to favor root trace/machine scope. Integration: produces stable “best value” metadata for consumers that do not want raw multi-scope rows. Risk: tie-breaking policy is embedded here and may not match every use case.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/traceinfo/trace.sql`
- Purpose: build `_metadata_by_trace`, a pivoted trace summary. Dependencies: raw `metadata`, `extract_metadata_for_trace`, `extract_metadata_for_machine`; it also aggregates distinct machine names per trace. Integration: reusable trace inventory table for multi-trace sessions. Risk: only metadata-backed traces appear; machine labeling falls back to `'Machine ' || machine_id`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/BUILD.gn`
- Registers tree-operation modules `filter.sql`, `propagate.sql`, `table_conversion.sql`. Integration: build bundle for new tree-pointer abstractions. Risk: source-list maintenance only.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/filter.sql`
- Purpose: tree filtering API over intrinsic tree pointers. Symbols: `_tree_constraint`, `_tree_where`, `_tree_filter`; all delegate to `__intrinsic_tree_*`. Integration: exposes RFC-style filter/reparent operations to SQL callers. Risk/study note: logic is C++-implemented, so SQL-visible validation and explainability are minimal.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/propagate.sql`
- Purpose: downward BFS-style propagation of derived columns through tree pointers. Symbol: `_tree_propagate_down(tree_ptr, specs...)`, delegated to intrinsic implementation. Integration: enables tree accumulation patterns without writing recursive SQL. Risk: spec parsing is string-based (`'SUM(x) AS y'`), so errors likely surface late/runtime.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/table_conversion.sql`
- Purpose: convert between ordinary `(id,parent_id,...)` tables and intrinsic tree pointers. Symbols: `_tree_from_table`, `_tree_to_table`, plus helper macros for projection/binding. Integration: bridge layer required by all tree operations. Risks/study notes: `_tree_to_table` explicitly hardcodes only six passthrough columns (`c4`..`c9`), so wider trees need extension.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/time/BUILD.gn`
- Declares `perfetto_sql_source_set("time")` with `conversion.sql`. Integration: build-only bundling for time helpers. Risk: source-list drift only.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/time/conversion.sql`
- Purpose: simple unit conversion helpers between ns/us/ms/s/min/hours/days. Symbols: `time_from_*` and `time_to_*` functions, all direct arithmetic. Integration: convenience layer for SQL authors to avoid magic constants. Risk: integer arithmetic only; return types vary (`TIMESTAMP` vs `LONG`) but all represent nanosecond counts.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/traced/BUILD.gn`
- Declares `perfetto_sql_source_set("traced")` with `stats.sql`. Integration: build-only module registration. Risk: source-list maintenance only.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/traced/stats.sql`
- Purpose: derive clone/flush latency metrics from `stats`. Symbols: `traced_clone_flush_latency` and `traced_trigger_clone_flush_latency`, keyed by `(buffer_id, machine_id, trace_id)` and computed from timestamp stat differences. Integration: trace-daemon operational diagnostics. Risks: depends on exact stat names and nonzero trigger/start timestamps; null-safe joining uses `IS` semantics for scoped nulls.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/v8/BUILD.gn`
- Declares `perfetto_sql_source_set("v8")` with `jit.sql`. Integration: build registration for V8-specific trace tables. Risk: source-list maintenance only.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/v8/jit.sql`
- Purpose: expose V8 isolate/script/function/JIT-code metadata. Symbols: public-ish `v8_isolate`, `v8_js_script`, `v8_wasm_script`, `v8_js_function` plus private `_v8_js_code`, `_v8_internal_code`, `_v8_wasm_code`, `_v8_regexp_code`; several decode base64 blobs. Integration: maps trace-side V8 JIT events to code objects/functions/scripts. Risks/study notes: many code views remain intentionally private; comments note V8 code movement/deletion complexity, while this file itself mostly surfaces raw imported state.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/BUILD.gn`
- Registers viz modules `flamegraph.sql`, `slices.sql`, `threads.sql`, `track_event_callstacks.sql` and depends on `summary`. Integration: UI/reporting-oriented SQL bundle. Risk: dependency on `summary` means build ordering matters.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/flamegraph.sql`
- Purpose: macro toolkit for flamegraph filtering, aggregation, hashing, grouping, and layout. Key symbols: `_viz_flamegraph_prepare_filter`, `_viz_flamegraph_filter_frames`, `_viz_flamegraph_accumulate`, `_viz_flamegraph_*_hash`, `_viz_flamegraph_merge_hashes`, local/global layout macros; deps on `graphs.scan` and `std.metasql.unparenthesize`. Integration: substantial SQL metaprogramming backbone for flamegraph UI generation. Risks/study notes: file is case-sensitive and intentionally formatter-disabled; complexity is high, so grouping/hash semantics are the main study target.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/slices.sql`
- Purpose: slice aggregation helpers for UI. Symbols: `_viz_slice_ancestor_agg` performs upward aggregation through slice trees; `_viz_slices_for_ui_table` unions contextual thread/process slices with all remaining slice tracks. Integration: creates a “UI-friendly” slice universe. Risk: the union intentionally broadens beyond thread/process tracks, so callers may see heterogeneous track semantics.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/BUILD.gn`
- Registers summary modules `counters.sql`, `processes.sql`, `slices.sql`, `threads.sql`, `trace.sql`, `track_event.sql`. Integration: build bundle for compact trace summaries used by viz/UI. Risk: source-list maintenance only.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/counters.sql`
- Purpose: minimal `_counter_track_summary` table listing tracks that have counters. Integration: seed summary used by higher-level UI logic. Risk: stores only distinct IDs, not stats about the counters themselves.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/processes.sql`
- Purpose: process-level activity summary. Symbols: `_process_track_summary`, heap profile summaries, `_thread_process_grouped_summary`, `_process_available_info_summary`; deps on `viz.summary.slices`, `viz.summary.threads`, plus profiling/heap tables. Integration: one-stop per-process availability/count summary for UI. Risks: extensive `coalesce`/subquery usage hides missing-data distinctions; only visible metrics are included.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/slices.sql`
- Purpose: `_slice_track_summary` aggregates count/min/max duration/max depth per `track_id`. Integration: base summary reused by thread/process/track-event summaries. Risk: open-ended slices (`dur = -1`) are not excluded, so min/max semantics depend on source data.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/threads.sql`
- Purpose: thread-level availability summary. Symbols: `_sched_summary`, `_thread_track_summary`, `_perf_sample_summary`, `_instruments_sample_summary`, `_thread_available_info_summary`. Integration: per-thread inventory for UI summary panes and process rollups. Risks: idle threads are excluded from sched summary but can still appear from other data sources; absence is represented by zero-filled coalesces.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/trace.sql`
- Purpose: tiny helper `_is_linux_machine(machine_id)` based on `metadata(system_name='Linux')`. Integration: lets viz code gate Linux-only interpretations such as kernel-thread detection. Risk: metadata-driven OS detection is only as reliable as import metadata.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/track_event.sql`
- Purpose: summarize track-event UI tracks and ordering. Important symbols: `_track_event_tracks_unordered`, `_min_ts_per_track`, `_track_event_has_children`, `_track_event_tracks_ordered_groups`; uses `track`, `counter_track`, `_track_event_tracks_with_callstacks`, arg-derived ordering metadata. Integration: drives track grouping/order/metadata for track-event visualization. Risks/study notes: ordering policy depends on source args (`child_ordering`, `sibling_order_rank`) and mixed counter/slice data; chronological order relies on minimum timestamp presence.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/threads.sql`
- Purpose: identify kernel threads for UI. Symbols: `_kernel_threads` uses `linux_kernel_threads` gated by `_is_linux_machine`; `_threads_with_kernel_flag` augments `thread` with `is_kernel_thread`. Integration: convenient classification layer for thread listings. Risk: explicitly Linux-only; non-Linux traces yield empty kernel-thread set.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/track_event_callstacks.sql`
- Purpose: private `_track_event_tracks_with_callstacks` table listing track IDs backed by `__intrinsic_track_event_callstacks`. Integration: UI feature flagging for callstack tabs on track-event tracks. Risk: narrow/private surface; consumers should not assume broader semantics than “track has callstacks”.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/BUILD.gn`
- Declares large `perfetto_sql_source_set("wattson")` covering CPU/GPU/TPU power-estimation, task attribution, UI, and curve modules. Integration: build manifest only in this subset, but it shows Wattson is a sizeable modular package. Risk/study note: because only the manifest is visible here, any research on Wattson behavior must stop at module inventory and dependency surface.
