## `sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/BUILD.gn`
Builds `counter_mipmap_operator` only when `enable_perfetto_trace_processor_sqlite` is on. The source set exposes the vtable/operator implementation and pulls in SQLite, plugin infrastructure, `ImplicitSegmentForest`, SQL engine, and `galloping_search`, which matches the implementation’s indexed-range aggregation design.

## `sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/counter_mipmap_operator.cc`
Implements a create-only SQLite virtual table `__intrinsic_counter_mipmap` over `(ts, value)` input, preloading all rows into `State{timestamps, forest}` and answering windowed `{min,max,last}` queries via `GallopingSearch` plus `ImplicitSegmentForest`. Key pieces are `kSchema`, `BestIndex` enforcing all hidden window args, `Filter` building batched window boundaries, and plugin registration through `RegisterSqliteModules`; risk points are eager full-materialization of the source SQL, unchecked `step_ts` semantics in `Filter`, and the expectation that input SQL returns exactly two columns in timestamp order.

## `sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/counter_mipmap_operator.h`
Declares the module contract: `Counter`, `Agg`, persistent `State`, per-connection `Context`, cursor buffers, SQLite entrypoints, and transaction/savepoint forwarding via `ModuleStateManager`. Study note: the comments define the intended SQL semantics and complexity target, and `kType = kCreateOnly` means this is not an eponymous table function but a stateful virtual table instance.

## `sources/perfetto/src/trace_processor/plugins/create_function/BUILD.gn`
Builds the `create_function` plugin behind the SQLite trace-processor flag. Dependencies show this feature is a SQL-front-end over parser/type machinery (`basic_types`, parser `function_util`, `sql_argument`) plus the SQL engine and plugin registry.

## `sources/perfetto/src/trace_processor/plugins/create_function/create_function.cc`
Defines SQL functions `create_function` and `experimental_memoize`. `CreateFunction::Step` validates three text args, parses a function prototype and return type, then delegates to `PerfettoSqlConnection::RegisterLegacyRuntimeFunction`; `ExperimentalMemoize::Step` enables memoization for an existing SQL function. Integration is entirely through plugin `RegisterFunctions`; main risks are runtime SQL definition failures surfacing only at call time and narrow accepted signatures/types enforced by parser helpers.

## `sources/perfetto/src/trace_processor/plugins/create_function/create_function.h`
Declares two SQLite scalar functions with `PerfettoSqlConnection` as user data: `create_function` with 3 args and `experimental_memoize` with 1 arg. The header documents user-facing intent and makes clear memoization is limited to Perfetto SQL functions created through `CREATE_FUNCTION`.

## `sources/perfetto/src/trace_processor/plugins/create_intervals/BUILD.gn`
Builds `create_intervals` under the SQLite trace-processor flag. The dependency mix highlights table-valued/dataframe output, sorted timestamp intrinsic types, storage access, and plugin registration.

## `sources/perfetto/src/trace_processor/plugins/create_intervals/create_intervals.cc`
Implements `__intrinsic_interval_create`, which pairs each sorted start timestamp with the first strictly greater end timestamp using a linear two-pointer scan and returns a `Dataframe` with `ts` and `dur`. Important symbols are `perfetto_sql::SortedTimestamps`, `AdhocDataframeBuilder`, and plugin registration with a `StringPool`; risks are strict reliance on pre-sorted inputs and the fact that unmatched trailing starts are silently dropped.

## `sources/perfetto/src/trace_processor/plugins/create_intervals/create_intervals.h`
Thin plugin declaration header for registering `__intrinsic_interval_create`. It exposes almost no policy itself; the behavior lives entirely in the `.cc`, so this file is mainly integration boilerplate.

## `sources/perfetto/src/trace_processor/plugins/create_view_function/BUILD.gn`
Builds the `create_view_function` plugin when SQLite support is enabled. Dependencies point to SQL parsing, connection execution, and plugin registration, but not table-generation helpers, consistent with simple SQL text rewriting.

## `sources/perfetto/src/trace_processor/plugins/create_view_function/create_view_function.cc`
Implements `create_view_function`, validating three text args and rewriting them into `CREATE OR REPLACE PERFETTO FUNCTION ... RETURNS TABLE(...) AS ...;` executed through `PerfettoSqlConnection`. Important details are `ParseFunctionName`, `kSqlTemplate`, and direct SQL execution; study note: `function_name_str` is parsed but unused, so parsing currently serves validation only, and correctness depends on raw SQL text composition.

## `sources/perfetto/src/trace_processor/plugins/create_view_function/create_view_function.h`
Declares the 3-argument `create_view_function` SQLite scalar function and plugin registration. It is the table-returning analogue to `create_function`, but the actual return-table schema remains purely string-defined.

## `sources/perfetto/src/trace_processor/plugins/critical_path/BUILD.gn`
Generates typed tables from `tables.py` and builds the `critical_path` plugin under the SQLite flag. Dependencies show this feature spans plugin registration, dataframe output, trace storage, and custom intrinsic pointer types like wakeup graphs and arrays.

## `sources/perfetto/src/trace_processor/plugins/critical_path/critical_path.cc`
Provides two intrinsics backing critical-path computation for scheduler spans: `WakeupGraphAgg` aggregates rows into a `WakeupGraph`, and `CriticalPathWalk` walks causal chains into `CriticalPathWalkTable` rows via iterative DFS over `Frame{node_id,window_start,window_end,depth,parent_node_id}`. Integration depends on generated table code and wakeup-graph pointer types; risks/study notes are the nuanced time-window clipping logic (`idle_dur`, `prev_id`, `waker_id`) and the visible oddity that `CriticalPathWalk` inherits `sqlite::AggregateFunction` yet is registered in `RegisterFunctions`, which is worth checking in the bindings layer.

## `sources/perfetto/src/trace_processor/plugins/critical_path/critical_path.h`
Documents the two backing intrinsics and the emitted schema `(root_id, depth, ts, dur, blocker_id, blocker_utid, parent_id)`. The header is useful as the contract for downstream flattening via `_intervals_flatten`.

## `sources/perfetto/src/trace_processor/plugins/critical_path/tables.py`
Defines generated table schema `CriticalPathWalkTable` exposed as `__intrinsic_critical_path_walk_out`, with high-performance writable columns for root/depth/timing/blocker hierarchy. This file is the ABI surface between the C++ walker and SQL consumers.

## `sources/perfetto/src/trace_processor/plugins/descendant/BUILD.gn`
Builds the `descendant` plugin plus a dedicated unittest target. Dependencies pull in slice/dataframe/storage tables and explicitly depend on the `ancestor` plugin/tables, showing this feature is part of the slice-relationship family.

## `sources/perfetto/src/trace_processor/plugins/descendant/descendant.cc`
Implements dynamic table function `descendant_slice(start_id)` by scanning candidate slices on the same track/time range and validating ancestry at ambiguous boundaries via `IsAncestor`. Important pieces are `GetDescendantsInternal`, the optimized cursor filters `(ts >=, track_id ==, depth >, ts <=)`, and materialization into `SliceSubsetTable`; the main risk is boundary-heavy correctness, especially for zero-duration or open-ended slices, which the code addresses with explicit parent-chain verification.

## `sources/perfetto/src/trace_processor/plugins/descendant/descendant.h`
Minimal plugin registration header for `DescendantPlugin`. It exposes no behavior beyond lifecycle/integration.

## `sources/perfetto/src/trace_processor/plugins/descendant/descendant_impl.h`
Declares the actual `Descendant` `StaticTableFunction`, its `Cursor`, supported `Type::kSlice`, cursor factory, spec/table-name methods, and reusable helper `GetDescendantSlices`. This header is the real implementation-facing API and notes reuse by connected-flow traversal.

## `sources/perfetto/src/trace_processor/plugins/descendant/descendant_unittest.cc`
Covers two key behaviors: `NULL` input yields an empty result, and a child instant slice at an uncle boundary is not misclassified as a descendant. These tests directly justify the extra boundary parent-chain walk in `descendant.cc`.

## `sources/perfetto/src/trace_processor/plugins/developer_functions/BUILD.gn`
Generates developer-only tables and builds the `developer_functions` plugin. Dependencies are lighter than most SQL plugins because this feature is a static table decoder over existing dataframe/query-plan structures, gated later by config.

## `sources/perfetto/src/trace_processor/plugins/developer_functions/dataframe_query_plan_decoder.cc`
Implements `__intrinsic_dataframe_query_plan_decoder`, a static table function that deserializes a dataframe query plan string and emits `BytecodeToString()` rows into a generated table. Integration is gated by `trace_context_->config.enable_dev_features`; risk is that malformed or unexpected serialized plans rely on `Deserialize` behavior without explicit local error handling beyond input type checks.

## `sources/perfetto/src/trace_processor/plugins/developer_functions/dataframe_query_plan_decoder.h`
Declares the decoder static table function and its cursor/table spec plumbing. It depends on generated `tables_py.h`, so the emitted schema is part of the function’s contract.

## `sources/perfetto/src/trace_processor/plugins/developer_functions/developer_functions.h`
Plugin declaration for developer-only static table functions. Study note: the comment names `__intrinsic_dataframe_query_plan_decode`, while the implementation/file names use `decoder`, so there is visible naming drift in documentation.

## `sources/perfetto/src/trace_processor/plugins/developer_functions/tables.py`
Defines `DataframeQueryPlanDecoderTable` with visible `bytecode_str` and hidden `serialized_bc`. The implementation only populates `bytecode_str`, so `serialized_bc` looks reserved/unused in this subset and is worth checking before relying on it.

## `sources/perfetto/src/trace_processor/plugins/dfs_weight_bounded/BUILD.gn`
Generates tables and builds `dfs_weight_bounded`; it also depends on `metrics_impl_zero` and `protozero`, signaling protobuf-encoded repeated-field inputs rather than plain SQL scalars. The plugin is always compiled under SQLite TP support.

## `sources/perfetto/src/trace_processor/plugins/dfs_weight_bounded/dfs_weight_bounded.cc`
Implements `__intrinsic_dfs_weight_bounded` as a `StaticTableFunction` over repeated-field protobuf blobs representing edges, roots, and target weights. Key parts are protobuf decoding, `ParseSourceToDestionationsMap`, `ParseRootToMaxWeightMap`, and iterative DFS with floor/ceiling weight semantics; risks include dependence on producer-side `RepeatedField` encoding, traversal order affecting which node crosses the threshold, and a misspelled helper name (`Destionations`) that hints this code has had limited cleanup.

## `sources/perfetto/src/trace_processor/plugins/dfs_weight_bounded/dfs_weight_bounded.h`
Simple plugin registration header for the bounded DFS feature. All semantics live in the `.cc`.

## `sources/perfetto/src/trace_processor/plugins/dfs_weight_bounded/tables.py`
Defines output table `__intrinsic_dfs_weight_bounded` with `(root_node_id, node_id, parent_node_id)`. Optional parent IDs reflect the per-root traversal tree rather than original graph edges.

## `sources/perfetto/src/trace_processor/plugins/dominator_tree/BUILD.gn`
Generates a dominator-tree table and builds the plugin under SQLite TP support. Dependencies include SQLite aggregate bindings, storage, and dataframe support, matching a table-returning aggregate.

## `sources/perfetto/src/trace_processor/plugins/dominator_tree/dominator_tree.cc`
Implements `__intrinsic_dominator_tree` via the Lengauer-Tarjan algorithm: `Graph` stores DFS/tree/semi-dominator state, `Forest` provides link/eval/path compression, and `Final` converts the computed dominator tree into a `Dataframe`. Integration is through an aggregate registration with `StringPool`; study notes are the iterative, non-recursive implementations for large graphs and the explicit error on graphs where DFS from root reaches only the root.

## `sources/perfetto/src/trace_processor/plugins/dominator_tree/dominator_tree.h`
Documents the aggregate’s arguments, returned schema, and algorithm choice. This header is important for understanding that the intrinsic is meant for macro use and is optimized for large heap-graph style datasets.

## `sources/perfetto/src/trace_processor/plugins/dominator_tree/tables.py`
Defines generated table `__intrinsic_dominator_tree` with `node_id` and optional `dominator_node_id`. The schema matches the aggregate’s `Final` conversion logic exactly.

## `sources/perfetto/src/trace_processor/plugins/etm_decode_chunk/BUILD.gn`
Builds the ETM decode-chunk plugin, always compiling the stub/header plus `etm_decode_trace_vtable.cc`, and conditionally adding the vtable header/importer dependency when `enable_perfetto_etm_importer` is enabled. This split matches the compile-time no-op fallback in the implementation.

## `sources/perfetto/src/trace_processor/plugins/etm_decode_chunk/etm_decode_chunk.h`
Minimal plugin registration header for ETM chunk decoding. Behavior is feature-gated in the `.cc`.

## `sources/perfetto/src/trace_processor/plugins/etm_decode_chunk/etm_decode_trace_vtable.cc`
Implements eponymous-only virtual table `__intrinsic_etm_decode_chunk` when the ETM importer buildflag is on, exposing decoded ETM elements plus derived timestamp/cycle/mapping/instruction-range metadata. Important symbols are `EtmDecodeChunkVtable::Cursor`, buffering around sync/timestamp pairing, `BestIndex` requiring `chunk_id`, and pointer-valued `instruction_range`; visible risks are likely bugs in `GetTypeMask` (`ToElementType(argv)` should probably use `type_value`) and `if (rc != SQLITE_OK || rc != SQLITE_DONE)` which is always true, plus state comments noting cumulative cycle correctness is fragile with multiple cursors.

## `sources/perfetto/src/trace_processor/plugins/etm_decode_chunk/etm_decode_trace_vtable.h`
Declares the ETM decode virtual table module type, `TraceStorage` context, `Vtab`, cursor hooks, and `kEponymousOnly` registration model. This is the SQLite ABI contract for the ETM decoder.

## `sources/perfetto/src/trace_processor/plugins/etm_iterate_range/BUILD.gn`
Builds ETM instruction-range iteration similarly to `etm_decode_chunk`, with importer-specific header and dependency only when ETM import is enabled. The build shape indicates a feature-gated virtual table over decoded instruction bytes.

## `sources/perfetto/src/trace_processor/plugins/etm_iterate_range/etm_iterate_range.h`
Plugin declaration header for instruction-range iteration. Runtime behavior is in the vtable implementation and compile-time stub path.

## `sources/perfetto/src/trace_processor/plugins/etm_iterate_range/etm_iterate_range_vtable.cc`
Implements eponymous-only virtual table `__intrinsic_etm_iterate_instruction_range`, taking a hidden `instruction_range` pointer and decoding each instruction into address/opcode/branch metadata using `TrcIDecode`. Key pieces are `IntructionCursor` state (`ptr_`, `end_`, `ocsd_instr_info`), `BestIndex` requiring equality on the hidden pointer column, and `orderByConsumed` for ascending `instruction_index`; risks are the typoed class name `IntructionCursor`, silent pointer-based coupling to ETM decode output, and no explicit error propagation from `Filter` back to caller.

## `sources/perfetto/src/trace_processor/plugins/etm_iterate_range/etm_iterate_range_vtable.h`
Declares the ETM iterate-range virtual table module with `TraceStorage` context and standard SQLite hooks. It depends on `InstructionRangeSqlValue` pointer typing from the ETM importer layer.

## `sources/perfetto/src/trace_processor/plugins/experimental_annotated_stack/BUILD.gn`
Generates the annotated-callstack table and builds the plugin. Dependencies show it is a storage/table-driven static table function over profiler tables, not a SQLite scalar/aggregate intrinsic.

## `sources/perfetto/src/trace_processor/plugins/experimental_annotated_stack/experimental_annotated_stack.cc`
Implements `experimental_annotated_callstack(callsite_id)`, walking the callsite parent chain and annotating frames based on mapping classification and a small FSM for ART/JNI/libart cleanup. Important symbols are `ClassifyMap`, `MapType`, FSM states `kInitial/kEraseLibart/kKeepNext`, and generated `ExperimentalAnnotatedCallstackTable`; risks are heuristic Android-specific classification and reliance on stable frame names like `art_jni_trampoline`.

## `sources/perfetto/src/trace_processor/plugins/experimental_annotated_stack/experimental_annotated_stack.h`
Simple plugin registration header for the annotated-stack feature. The experimental status is reflected only in naming/comments.

## `sources/perfetto/src/trace_processor/plugins/experimental_annotated_stack/tables.py`
Defines SQL table `experimental_annotated_callstack` with explicit non-implicit `id`, callsite/frame IDs, depth, parent, and string annotation. This schema makes annotation a per-callsite materialized property rather than a computed expression.

## `sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/BUILD.gn`
Builds the flamegraph plugin and its helper algorithms under SQLite TP support. Dependencies bring in profiler/importer/storage/table layers, consistent with constructing flamegraph trees from heap graphs, heap profiles, and perf samples.

## `sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/experimental_flamegraph.cc`
Implements `experimental_flamegraph(profile_type, ts, ts_constraints, upid, upid_group, focus_str)` as a static table function dispatching to heap graph, heap profile, or perf flamegraph builders, then optionally filtering/focusing rows. Important logic includes argument validation, `ExtractProfileType`, focus propagation/cumulative recomputation, and `Matcher`; visible risk is a likely bug in `ParseTimeConstraint` where the last branch repeats `">="` but returns `Lt`, suggesting `"<"` was intended.

## `sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/experimental_flamegraph.h`
Plugin declaration header for the experimental flamegraph table function. Semantics are all in the `.cc` and helper algorithm file.

## `sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/flamegraph_construction_algorithms.cc`
Contains the heavy lifting for building flamegraph trees: merging callsites by symbolized frame/mapping lineage, aggregating heap allocation metrics, and aggregating perf sampling counts with parent cumulative rollups. Key symbols are `MergedCallsite`, `BuildFlamegraphTableTreeStructure`, `BuildHeapProfileFlamegraph`, and `BuildNativeCallStackSamplingFlamegraph`; study notes include deliberate default timestamps on non-leaf rows, symbol-set expansion into multiple merged frames, and focus on cumulative parent propagation rather than exact temporal geometry.

## `sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/flamegraph_construction_algorithms.h`
Declares `TimeConstraints` plus heap-profile and perf flamegraph builders. It is the narrow contract consumed by `experimental_flamegraph.cc`.

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/BUILD.gn`
Generates `experimental_flat_slice` tables, builds the plugin, and defines a unittest target. Dependencies show it is a storage/table/dataframe feature with explicit tests for transformation logic.

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/experimental_flat_slice.cc`
Implements `experimental_flat_slice(start_ts, end_ts)` and the core flattening algorithm that converts nested per-track slice stacks into “deepest active slice only” segments plus sentinel gaps. Important symbols are `ComputeFlatSliceTable`, per-track `ActiveSlice`/`Track`, sentinel insertion, and post-pass termination; risks/study notes are intentional exclusion of slices starting before `start_bound`, ignored instant slices, and potentially expensive full-table iteration before time filtering optimization.

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/experimental_flat_slice.h`
Minimal plugin registration header for experimental flat slices. All operational details are delegated to the implementation header and `.cc`.

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/experimental_flat_slice_impl.h`
Declares the real `ExperimentalFlatSlice` `StaticTableFunction`, cursor, spec/table-name methods, and test-visible `ComputeFlatSliceTable`. The header comments are substantive: they define the flattening model, gap-slice behavior, and the asymmetry between start-bound handling and end-bound truncation.

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/experimental_flat_slice_unittest.cc`
Tests the flattening algorithm on nested stacks, back-to-back slices with gaps, deep nesting, and bound clipping. The expected zero-duration sentinel rows are especially useful for understanding how the implementation marks transitions.

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/tables.py`
Defines SQL table `experimental_flat_slice` with visible slice identity/timing columns plus hidden `start_bound`/`end_bound`. The schema documents this as a slice-group experimental table and preserves `source_id` so consumers can map flat rows back to original slices.

## `sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/BUILD.gn`
Generates layout tables, builds the plugin, and sets up unit tests. Dependencies indicate a storage/table/dataframe transformation over slices, similar in shape to other static-table experimental utilities.

## `sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/experimental_slice_layout.cc`
Implements `experimental_slice_layout(track_id_csv)` by selecting slices on requested tracks, grouping each root “stalactite”, assigning non-overlapping `layout_depth`s, and caching results keyed by the raw filter string. Important symbols are `GroupInfo`, `InsertSlice`, `ComputeLayoutTable`, and the cache of `CachedRow`; risks are quadratic-ish worst-case layout search despite a fallback heuristic, cache misses for equivalent but differently ordered filter strings, and reliance on comma-separated string parsing instead of typed lists.

## `sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/experimental_slice_layout.h`
Minimal plugin declaration for experimental slice layout. The actual table schema and algorithm are outside this header.
