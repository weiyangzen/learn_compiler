## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/syntaqlite_perfetto.h`
Generated amalgamated C API for Perfetto’s Syntaqlite dialect: compiler shims, cflag model, allocator/export config, core types, dialect loading, parser/tokenizer/incremental APIs, and Perfetto-specific AST/token declarations. Important ABI surfaces are `SyntaqliteCflags` fixed 3-byte layout, `SyntaqliteDialectTemplate`/`SyntaqliteDialect`, stable parser return codes, many parser-owned pointer lifetimes, and generated `SYNTAQLITE_TK_*`/`SyntaqliteNodeTag` values used elsewhere. Integration role is foundational: Perfetto’s tokenizer wrapper and any SQL parsing/macro/span tooling depend on these exact declarations; main risks are generated-layout drift, stale hardcoded token ids in C++ wrappers, and misuse of statement-relative vs expansion-layer offsets or parser-owned buffers.

## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/utils.h`
Tiny C++ helper that converts a `SyntaqliteTextSpan` to authored source text via `syntaqlite_parser_span_text`, returning `std::string_view` without allocation. Dependency is only the amalgamated header; integration role is to normalize span access back to call-site text instead of macro-expanded text. Risk is lifetime: returned view aliases parser-owned/current input memory and becomes invalid after parser advance/reset/destroy.

## `sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/BUILD.gn`
Defines `tokenizer` source set and its unit tests, guarded by `assert(enable_perfetto_trace_processor_sqlite)`. Dependencies show this wrapper sits above Perfetto base/sqlite layers and directly depends on `../syntaqlite`. Study note: test target links both Perfetto sqlite and gtest, so tokenizer API is intended as a stable local abstraction with explicit coverage.

## `sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer.cc`
Implements `SqliteTokenizer` as a thin RAII wrapper over `syntaqlite_tokenizer_create_with_dialect(..., syntaqlite_perfetto_dialect())`, plus substring/traceback/rewrite helpers over `SqlSource`. Important symbols are the static_asserts binding local `sql_token::k*` constants to generated `SYNTAQLITE_TK_*`, `Next()` returning an end sentinel as `{empty, kIllegal}`, and pointer-arithmetic-based `Substr`/`Rewrite` methods. Main risks are token-id drift, invalid token/string_view use after `Reset`, and reliance on all tokens originating from the current `SqlSource` buffer.

## `sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer.h`
Public C++ tokenizer facade that hides the large generated header by forward-declaring `SyntaqliteTokenizer` and re-exporting selected token ids as `sql_token::k*` constants. Key API pieces are `Token`, `IsTerminal`, `Next*` methods, substring/rewrite helpers, and explicit non-copyable/non-movable semantics around an opaque tokenizer handle. Integration role is to give Perfetto SQL code a small tokenizer contract; risk is the hardcoded token-number ABI that must stay synchronized with generated Syntaqlite output.

## `sources/perfetto/src/trace_processor/perfetto_sql/tokenizer/sqlite_tokenizer_unittest.cc`
Covers basic tokenizer behavior: empty input, whitespace-only input, semicolon parsing, a simple `SELECT * FROM slice;`, and end-of-input traceback behavior. Important test pattern is `Tokenize` looping until `t.str.empty()`, matching the implementation’s EOF sentinel contract rather than a dedicated EOF type. Coverage is intentionally narrow; gaps include comments, variables, non-ASCII, malformed SQL, and rewrite/substr helper behavior.

## `sources/perfetto/src/trace_processor/plugins/ancestor/BUILD.gn`
Builds generated table code from `tables.py`, the `ancestor` plugin source set, and unit tests. Dependency list shows this plugin is a static table-function plugin layered on storage, dataframe, tables, and core plugin registration. Study note: generated table code is a required part of the plugin’s ABI surface, not just an implementation detail.

## `sources/perfetto/src/trace_processor/plugins/ancestor/ancestor.cc`
Implements ancestor traversal for slice rows and stack-profile-callsite rows, then registers both as static table functions. Core logic is template `GetAncestors`, which walks `parent_id()` links, appends row numbers, then reverses to restore sorted/id order before materializing either `SliceSubsetTable` or `AncestorStackProfileCallsiteTable`. Risks are minimal validation beyond `TryCastId`, dependence on parent chains being acyclic, and duplicated row-copy code that must stay aligned with generated table schemas.

## `sources/perfetto/src/trace_processor/plugins/ancestor/ancestor.h`
Minimal plugin entrypoint exposing only `ancestor::RegisterPlugin()`. Integration role is decoupling callers from implementation classes while enforcing registration-before-plugin-set construction. No logic here; main study note is that actual table-function types live in the `_impl.h/.cc` pair.

## `sources/perfetto/src/trace_processor/plugins/ancestor/ancestor_impl.h`
Defines the `Ancestor` static table-function class, cursor subclasses, enum `Type`, and test-visible `GetAncestorSlices` helper. Important dependencies are generated tables (`tables_py.h`), storage tables, and `StaticTableFunction`. Risk is that `Type` numeric values and table schema copies must remain coherent with callers and generated table definitions.

## `sources/perfetto/src/trace_processor/plugins/ancestor/ancestor_unittest.cc`
Tests null-constraint handling for both slice and stack-profile-callsite modes by ensuring a NULL input returns an empty dataframe even when storage is non-empty. This validates `Run`’s early-null path rather than traversal semantics. Missing coverage includes valid ancestor chains, invalid ids, ordering, and error messages.

## `sources/perfetto/src/trace_processor/plugins/ancestor/tables.py`
Declares two generated helper tables: `SliceSubsetTable` mirroring selected slice columns and `AncestorStackProfileCallsiteTable` for callsite ancestry. Important configuration is `add_implicit_column=False`, explicit sorted `id` columns, and `READ_AND_HIGH_PERF_WRITE` on copied optional/string fields. Integration role is schema generation for plugin-returned dataframes; risk is schema drift versus the row-construction code in `ancestor.cc`.

## `sources/perfetto/src/trace_processor/plugins/args/BUILD.gn`
Build target for the args plugin, linking plugin infrastructure, sqlite bindings, storage, metadata tables, JSON helpers, and args utilities. This dependency mix signals two exposed SQL functions backed by trace storage and JSON serialization. No tests are declared here in the visible subset.

## `sources/perfetto/src/trace_processor/plugins/args/args.cc`
Registers `extract_arg` and `__intrinsic_arg_set_to_json`, then implements recursive JSON emission for `ArgNode`/`Variadic`. Important symbols are `WriteVariadic`, `WriteArgNode` overload set, `ExtractArgFunction::Step` type-checking and row lookup through `ArgExtractor`, and `ArgSetToJson::Step` reusing a filtered cursor, `ArgSet`, and `JsonSerializer` for lower allocation churn. Risks are lossy JSON handling for `Variadic::Type::kJson` (currently emitted as string), reliance on storage-backed string lifetime, and duplicate-key/arg-shape behavior delegated to `ArgSet::AppendArg`.

## `sources/perfetto/src/trace_processor/plugins/args/args.h`
Declares the two sqlite function wrappers and their reusable per-function `Context` state. Important configuration is `kName`, fixed arity, `ArgExtractor` for direct lookups, and a prebuilt filtered `ArgTable::ConstCursor` for JSON conversion. Integration role is binding trace storage and helper state into sqlite UDF registrations; risk is state reuse assumptions if underlying cursor/filter semantics change.

## `sources/perfetto/src/trace_processor/plugins/art_heap_graph_functions/BUILD.gn`
Builds a plugin exposing ART heap graph helper SQL functions, with dependencies on plugin core, sqlite, storage, and JSON serialization. The target has no explicit unit tests in this subset. Study note: this plugin is intentionally storage-backed, not a pure SQL/utility layer.

## `sources/perfetto/src/trace_processor/plugins/art_heap_graph_functions/art_heap_graph_functions.cc`
Defines two intrinsic functions over HPROF primitive-array blobs: raw bytes passthrough and JSON decoding. Key logic is `ElementSize`, bounds checking against `element_count * elem_size`, `__intrinsic_heap_graph_array` returning `StaticBytes`, and `__intrinsic_heap_graph_array_json` decoding primitive arrays with `memcpy`; notably `long` values are stringified to preserve JSON precision. Risks include silent NULL on invalid blob ids/shape, host-endian/native-format assumptions, and no explicit handling for unsupported element types beyond emitting an empty JSON array body.

## `sources/perfetto/src/trace_processor/plugins/art_heap_graph_functions/art_heap_graph_functions.h`
Header-only registration surface documenting the two intrinsic functions and their NULL/out-of-range semantics. Integration role is discovery and plugin registration, not data modeling. Study note: comments document native little-endian behavior, which is the key external contract here.

## `sources/perfetto/src/trace_processor/plugins/base64_functions/BUILD.gn`
Defines a small plugin target for base64 helpers with dependencies on plugin infrastructure, sqlite, and Perfetto base utilities. No tests are visible. This is a utility-style plugin with no storage dependency.

## `sources/perfetto/src/trace_processor/plugins/base64_functions/base64.cc`
Implements `__intrinsic_base64_decode`, accepting text or blob, rejecting numeric inputs, decoding with `base::Base64Decode`, and returning ownership-transferred raw bytes to SQLite. Important details are `base::Base64DecSize`, `malloc` + `FreeDeleter`, and `sqlite::result::RawBytes(..., free)`. Risks are function-name discoverability only through registration, invalid-input erroring rather than NULL, and manual allocation path correctness depending on decoder length contracts.

## `sources/perfetto/src/trace_processor/plugins/base64_functions/base64_functions.h`
Minimal registration header for the base64 plugin. Purpose is only plugin exposure and separation from implementation. No additional symbols or contracts beyond `RegisterPlugin()`.

## `sources/perfetto/src/trace_processor/plugins/connected_flow/BUILD.gn`
Builds generated table code, the connected-flow plugin, and unit tests, with explicit deps on `ancestor` and `descendant`. This shows connected-flow is a higher-level traversal plugin composed from lower-level relative-traversal helpers plus flow tables. Study note: table generation is part of the plugin’s returned-schema contract.

## `sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow.cc`
Implements connected-flow search via an internal BFS over slices plus optional ancestor/descendant expansion. Important symbols are visit-mode enums, `BFS` queue/`known_slices_` dedupe, `GoByFlow`, `GoToRelatives`, mode-specific traversal in `Cursor::Run`, and optional caching of a prebuilt `FlowGraph` when the flow dataframe is finalized. Risks are no explicit dedupe for `flow_rows_` if reachable through multiple paths, dependence on descendant/ancestor helpers for correctness, and cache invalidation assumptions tied only to `finalized()`.

## `sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow.h`
Minimal plugin registration header for connected-flow. It exists to expose `RegisterPlugin()` without leaking implementation types. Study note: actual mode/table-function API is private to `_impl.h`.

## `sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow_impl.h`
Defines `FlowGraph` adjacency caches and the `ConnectedFlow` static table-function class. Important implementation contract is `FlowGraph::Build` indexing `slice_out` and `slice_in` row numbers, plus `Cursor` retaining an optional cached graph and a descendant cursor. Risk centers on adjacency vectors mirroring table row order and on memory growth if very large finalized flow tables are cached per cursor lifetime.

## `sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow_unittest.cc`
Single regression-style test ensuring NULL input returns an empty result table even when slice storage is non-empty. This validates the null-constraint branch only. Missing coverage includes direct/incoming/outgoing traversal semantics, relative expansion, duplicate suppression, and graph caching behavior.

## `sources/perfetto/src/trace_processor/plugins/connected_flow/tables.py`
Defines generated `ConnectedFlowTable` with `slice_out`, `slice_in`, optional `trace_id`, and optional `arg_set_id`. Schema is simple and SQL-hidden (`not_exposed_to_sql`), intended as the dataframe shape returned by plugin functions. Risk is keeping row-construction order in `connected_flow.cc` aligned with this schema.

## `sources/perfetto/src/trace_processor/plugins/core_functions/BUILD.gn`
Build target for core SQL functions/window functions; sources are only headers plus `plugin.cc`. Dependencies show it is a light sqlite/plugin extension layer with no storage dependency. Study note: window function implementation is header-only in this subset.

## `sources/perfetto/src/trace_processor/plugins/core_functions/core_functions.h`
Minimal registration header for the core-functions plugin. Purpose is stable plugin exposure. No logic or extra contracts beyond `RegisterPlugin()`.

## `sources/perfetto/src/trace_processor/plugins/core_functions/plugin.cc`
Registers the `LAST_NON_NULL` window function through `RegisterWindowFunctions`. Integration role is centralizing window-function exposure into the plugin system instead of direct sqlite registration. Risk is low; all behavior is delegated to `window_functions.h`.

## `sources/perfetto/src/trace_processor/plugins/core_functions/window_functions.h`
Implements `LastNonNullAggregateContext` and `LastNonNull` SQLite window function. Key behavior: `PushBack` duplicates the latest non-null `sqlite3_value`, `PopFront` tracks window shrinkage by index, `Value` emits the current cached value, and `Final` returns it then frees owned state; static_asserts require trivial/standard-layout storage because SQLite allocates the context with raw memory semantics. Main risks are manual lifetime management around `sqlite3_value_dup/free`, correctness depending on window callbacks arriving in expected order, and no copy/move protections because the context is raw-memory managed.

## `sources/perfetto/src/trace_processor/plugins/counter_intervals/BUILD.gn`
Builds a storage/sqlite/plugin-backed counter-intervals plugin with dependencies on dataframe builders and typed Perfetto SQL intrinsics. This is more than a scalar UDF: it returns a dataframe/table object. No tests are visible in the subset.

## `sources/perfetto/src/trace_processor/plugins/counter_intervals/counter_intervals.cc`
Implements `__intrinsic_counter_intervals`, producing an ad hoc dataframe from a `PartitionedCounter*` plus mode string and trace end timestamp. Important details are strict handling of the first arg (`leading` supported, `lagging` rejected), fixed output schema (`id`, `ts`, `dur`, `track_id`, `value`, `next_value`, `delta_value`), sparse-null builder configuration, and per-track interval derivation where the last duration is `trace_end - last_ts`. Risks are unchecked assumptions that per-partition vectors are non-empty and aligned, the hardcoded unsupported `lagging` mode, and returned empty table behavior when the pointer arg is absent.

## `sources/perfetto/src/trace_processor/plugins/counter_intervals/counter_intervals.h`
Registration header for the counter-intervals plugin; includes only types needed by users of the registration surface. Comment says “interval intersect related functions,” which is slightly broader wording than the visible implementation. Study note: exposed surface is intentionally tiny despite the function returning a typed dataframe object internally.
