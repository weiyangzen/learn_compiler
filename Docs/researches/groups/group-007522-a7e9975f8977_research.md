## `sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator_unittest.cc`
- Purpose: exhaustive golden/validation test suite for `StructuredQueryGenerator`, asserting generated SQL text, collected module/preamble metadata, shared-query handling, and validation failures.
- Important symbols: `ToProto` converts textproto into `PerfettoSqlStructuredQuery` bytes using `kPerfettosqlDescriptor`; `EqualsIgnoringWhitespace` normalizes SQL formatting differences; tests use `Generate`, `GenerateById`, `AddQuery`, `ComputeReferencedModules`, `ComputePreambles`, and `referenced_queries`.
- Coverage visible here: table/sql/simple-slices sources; filters and nested experimental filter groups; column projection/transforms; aggregations (`SUM`, `COUNT`, `COUNT_DISTINCT`, `MEDIAN`, `PERCENTILE`, `CUSTOM`, duration-weighted mean); joins, unions, add-columns, filter-in, interval intersect, filter-to-intervals, create-slices, counter-intervals, time-range, order/limit/offset, shared query inlining, CTE collision avoidance, SQL formatting.
- Dependencies/integration: relies on generated proto descriptors, `protozero::TextToProto`, gTest/gMock, and status matchers; acts as the behavioral spec for the generator’s SQL contract and module dependency reporting.
- Risks/study notes: this is heavily string-golden based, so benign formatting changes will break tests; many tests intentionally show no identifier sanitization/escaping for user-supplied expressions and partition columns, which documents a trust-the-input model and corresponding SQL-injection/invalid-SQL risk at generation time.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/BUILD.gn`
- Purpose: GN target defining the PerfettoSQL intrinsic custom-type headers packaged as source set `types`.
- Important configuration: guarded by `assert(enable_perfetto_trace_processor_sqlite)`; optional `symbolization_input.h` and LLVM symbolizer C API dependency are added only when `enable_perfetto_llvm_symbolizer` is enabled.
- Dependencies: `default_deps`, Perfetto base/basic-types, and `src/trace_processor/containers`; this makes the type aliases/structs available to intrinsic implementations without separate compilation units.
- Integration role: central registration point for custom value carrier types used by SQLite/PerfettoSQL intrinsics.
- Risks/study notes: because this is a header-only source set, ABI/layout stability of the structs matters to any code storing them in SQLite auxdata or custom-function state.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/array.h`
- Purpose: minimal aliases for typed arrays exchanged between SQL and C++.
- Important symbols: `IntArray`, `DoubleArray`, `StringArray`.
- Dependencies: only STL containers/types.
- Integration role: reused by higher-level container types such as `RowDataframe`.
- Risks/study notes: no wrapper metadata or type tag here, so type identity is compile-time only; callers need external agreement on semantics.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/counter.h`
- Purpose: in-memory partitioned representation of counter tracks.
- Important symbols: `CounterTrackPartition` stores parallel `id/ts/val` vectors plus `last_equal_*` state; `PartitionedCounter` exposes `kName = "COUNTER_TRACK_PARTITIONS"` and a hashed map keyed by `int64_t`.
- Dependencies: Perfetto `FlatHashMap` and `AlreadyHashed`.
- Integration role: likely passed through intrinsic functions that compute counter-derived intervals/windows.
- Risks/study notes: parallel vectors require strict size/ordering invariants externally; `last_equal_*` fields are uninitialized unless producer code sets them, so construction discipline matters.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/node.h`
- Purpose: simple graph container.
- Important symbols: `Node { std::vector<uint32_t> outgoing_edges; }`, `using Graph = std::vector<Node>`.
- Dependencies: STL only.
- Integration role: generic adjacency-list type for graph-oriented intrinsics.
- Risks/study notes: no node metadata, bounds checks, or edge semantics in the type itself; correctness is entirely producer/consumer-defined.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/partitioned_intervals.h`
- Purpose: custom type for partitioned interval storage/intersection support.
- Important symbols: `Partition` with `intervals`, `sql_values`, `is_nonoverlapping`, `last_interval`; `Partitions` hashed by `uint64_t`; `PartitionedTable::kName = "INTERVAL_TREE_PARTITIONS"` and nested `UserData { StringPool* pool; }`.
- Dependencies: `Interval`, `SqlValue`, `interval_intersector.h`, `StringPool`, Perfetto hash map utilities.
- Integration role: backing structure for interval-related intrinsics/macros, preserving partition-column names and optional pooled-string context.
- Risks/study notes: `intervals` and `sql_values` are parallel state; `UserData` is a raw pointer with lifetime managed elsewhere; `is_nonoverlapping` and `last_interval` are optimization hints that become correctness-sensitive if stale.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/row_dataframe.h`
- Purpose: row-major table-like carrier between SQL and C++ with optional O(1) row lookup by id.
- Important symbols: `column_names`, `id_to_cell_index`, `cells`, `id_column_index`; helper methods `RowForId`, `FindColumnWithName`, `size`.
- Dependencies: `array.h`, `value.h`, STL algorithms/optional.
- Integration role: generic interchange format for intrinsic/table implementations that need structured row access without full table abstractions.
- Risks/study notes: `RowForId` assumes `id_to_cell_index[id]` is valid and that `cells` are densely row-major; `size()` divides by `column_names.size()`, so empty schemas would be problematic unless prevented by callers.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/sorted_timestamps.h`
- Purpose: typed wrapper for ascending timestamps used by interval-creation intrinsics.
- Important symbols: `SortedTimestamps::kName = "SORTED_TIMESTAMPS"` and `timestamps`.
- Dependencies: STL only.
- Integration role: explicit intermediate type bridging an aggregate collection step and a scalar interval-construction step.
- Risks/study notes: ordering is a contract only in comments; the type itself does not enforce sortedness.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/struct.h`
- Purpose: fixed-capacity heterogeneous record type.
- Important symbols: `Struct::kMaxFields = 8`, `fields` as `array<pair<string, Value>, 8>`, and `field_count`.
- Dependencies: `value.h`, STL array/utility/string.
- Integration role: compact named-field payload for intrinsics that need small structured returns/arguments.
- Risks/study notes: hard 8-field cap is silent in the type; overflow prevention must happen in callers.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/symbolization_input.h`
- Purpose: batches symbolization requests for LLVM-backed symbolization.
- Important symbols: `SymbolizationInput::kName = "SYMBOLIZATION_INPUT"`, `requests`, `binary_paths`, `mapping_id_and_address`.
- Dependencies: `llvm_symbolizer_c_api.h`, STL.
- Integration role: packages raw C API requests together with owned string storage and join-back metadata.
- Risks/study notes: comments note that `requests[i].binary_path` points into `binary_paths`; any reallocation or reordering after setup can invalidate pointers.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/value.h`
- Purpose: core scalar variant used by several intrinsic container types.
- Important symbols: `using Value = std::variant<std::monostate, int64_t, double, std::string>` and `ValueIndex<T>()`.
- Dependencies: STL variant/string.
- Integration role: normalizes scalar payload handling for row/struct containers.
- Risks/study notes: supported types are intentionally narrow; `ValueIndex` enforces this via `static_assert`, so adding new scalar kinds is an ABI/API change across all containers.

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/wakeup_graph.h`
- Purpose: typed container for wakeup/critical-path graph traversal.
- Important symbols: `WakeupNode` fields mirror `_wakeup_graph` table columns; `WakeupGraph::kName = "WAKEUP_GRAPH"` stores `nodes_by_id` as `vector<optional<WakeupNode>>`.
- Dependencies: STL optional/vector.
- Integration role: consumed by `__intrinsic_critical_path_walk` per comment; direct-id indexing optimizes lookup.
- Risks/study notes: design assumes wakeup-graph ids are dense enough for vector indexing; sparse ids would waste memory.

## `sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/BUILD.gn`
- Purpose: GN target for the PerfettoSQL lineage resolver library.
- Important configuration: gated by `enable_perfetto_trace_processor_sqlite`; target includes `lineage_resolver.cc/.h`.
- Dependencies: base utilities plus `parser:intrinsic_macro_expansion` and `syntaqlite`, indicating analysis depends on actual macro expansion and SQL AST parsing.
- Integration role: documented consumer is `trace_processor_shell analyze lineage`, but target is reusable by any in-tree caller.
- Risks/study notes: dependency on parser/macro machinery means lineage results track parser behavior closely, not a separate simplified grammar.

## `sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/lineage_resolver.cc`
- Purpose: discovers `.sql` modules, parses them in two passes, expands macros, indexes symbol definitions, and resolves cross-module references plus missing includes/errors.
- Important symbols/flow: `ModuleNameFromRelPath`; `RawRefs`, `ScratchSymbol`, `ScratchModule`; `MacroRegistry` plus `MacroLookupCb`; `CollectStatementRefs`; `PassA` collects module includes, top-level defined symbols, and macro bodies; `PassB` reparses with macro lookup to collect refs from expanded ASTs; `Materialise` and `MaterialiseModule` resolve refs into `uses`, `implicit_uses`, and `intrinsics_or_external`; `Resolver::Resolve` sorts/dedupes discovered modules and flags symbol collisions.
- Dependencies: file walking/reading, `syntaqlite` parser/token spans, shared intrinsic macro expander, Perfetto hash maps/string utils/logging.
- Integration role: converts source trees into `ResolvedModule` records, treating `prelude.*` as implicit and expanding both intrinsic and user macros so macro-body references are attributed to callers.
- Risks/study notes: discovery dedupes by module name with first-found-wins after sort, so duplicate modules across roots are silently shadowed except for symbol-level collisions; relation/function/macro resolution is by bare name only, so same-name definitions across modules are ambiguous and reported as errors but still resolved deterministically to first-defined; only table/view/function bodies collect refs, not delegating-function or macro bodies directly.

## `sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/lineage_resolver.h`
- Purpose: public API and data model for lineage resolution.
- Important symbols: `SymbolRef`, `SymbolRefsByModule`, `DefinedSymbol`, `ResolvedModule`, `Resolver`.
- Dependencies: `FlatHashMap`, STL strings/vectors/unordered_set.
- Integration role: exported contract for callers wanting per-module defined symbols, explicit/implicit uses, undeclared dependencies, and parse errors.
- Risks/study notes: `kind` is stringly typed (`"table" | "view" | "function" | "macro"`), so downstream code must treat it as open text rather than enum-safe API.

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/BUILD.gn`
- Purpose: GN definitions for parser-related source sets and unit-test targets.
- Important configuration: `intrinsic_macro_expansion` is split out as its own source set; `parser` adds warning suppressions `-Wno-old-style-cast` and `-Wno-switch-enum`; test-only targets `unittests` and `test_utils` package parser tests/helpers.
- Dependencies: parser depends on syntaqlite, SQLite, base, metatrace, sql argument utilities, and intrinsic macro expansion.
- Integration role: separates reusable macro-expansion support from the main parser and exposes unit-test assembly.
- Risks/study notes: warning suppressions indicate deliberate interop with generated/C-style parser APIs.

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/function_util.cc`
- Purpose: helper utilities for Perfetto SQL function prototype parsing and SQLite argument binding/error normalization.
- Important symbols: `FunctionPrototype::ToString`; `ParseFunctionName`; `ParsePrototype`; `SqliteRetToStatus`; `MaybeBindArgument`; `MaybeBindIntArgument`.
- Dependencies: `sql_argument` parsing/validation, SQLite C API, Perfetto status helpers.
- Integration role: used by parser/runtime code that defines or executes `CREATE PERFETTO FUNCTION` bodies with named bind parameters.
- Risks/study notes: prototype parsing is deliberately simple string parsing around `(` and `)`; it validates alphanumeric function names but delegates full argument grammar to `sql_argument`; unused bind parameters are silently ignored by design.

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/function_util.h`
- Purpose: declarations for function parsing/binding helpers.
- Important symbols: `FunctionPrototype` with equality operators and serialized form; function declarations for parse/bind/status helpers.
- Dependencies: SQLite C API, Perfetto status/string view, `sql_argument`.
- Integration role: small shared interface between parser and execution layers.
- Risks/study notes: API exposes SQLite handle types directly, so callers stay coupled to SQLite-level execution.

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/intrinsic_macro_expansion.cc`
- Purpose: expands a small set of built-in PerfettoSQL intrinsic macros on raw token streams.
- Important symbols: tokenizer helpers `IsSkippable`/`NextNonWs`; `IntrinsicMacroExpander::SplitParenList`; `BuildApply`; `TryExpand`; supported names are `__intrinsic_stringify`, `__intrinsic_stringify_ignore_table`, and token-apply variants.
- Dependencies: `syntaqlite` tokenizer/dialect, base whitespace trimming, Perfetto logging.
- Integration role: shared by both runtime parser and lineage resolver so intrinsic macro expansion is consistent and byte-exact.
- Risks/study notes: `SplitParenList` intentionally preserves raw token text and only rejects malformed top-level structure; unknown tokens/placeholders pass through at higher layers, so correctness depends on later SQL execution/expansion stages.

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/intrinsic_macro_expansion.h`
- Purpose: interface for the intrinsic macro expander.
- Important symbols: `ExpandStatus` enum and `IntrinsicMacroExpander` with reusable scratch tokenizer/buffers plus `body()`.
- Dependencies: `syntaqlite_perfetto.h`, STL strings/views/vectors.
- Integration role: stable reusable component for parser-side macro expansion callbacks.
- Risks/study notes: `body()` is only valid until next `TryExpand`; the class is non-copyable/non-movable because it owns parser-state resources.

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_parser.cc`
- Purpose: main PerfettoSQL parser implementation built on syntaqlite, converting statements into typed parser output while preserving macro-expansion-aware source tracebacks.
- Important symbols/flow: `SpanText`; `BuildArgDefs` and `BuildReturnType`; `MacroRewriteBuilder` reconstructs nested `SqlSource::Rewriter` trees from flat syntaqlite rewrite records; `ParseCreateTable/View/Function/DelegatingFunction/Index/Macro/Include/DropIndex`; `PerfettoSqlParser::Impl` owns the syntaqlite parser and macro lookup bridge; `Impl::LookupMacro` first tries `IntrinsicMacroExpander`, then user macro registry with `$param` passthrough.
- Dependencies: syntaqlite parser/dialect, `SqlSource`, `function_util`, `sql_argument`, base status/hash/string helpers.
- Integration role: central frontend for PerfettoSQL source ingestion, statement splitting, macro expansion, and statement classification into engine-level actions.
- Risks/study notes: macro error/source mapping logic is complex and offset-sensitive; it relies on syntaqlite invariants about rewrite ordering and statement-relative offsets; JOINID type hints are stripped by truncating at `(` before type lookup; non-Perfetto statements fall through as generic `SqliteSql`, so callers must decide how to execute or reject them.
