## `sources/perfetto/src/trace_processor/sqlite/module_state_manager.h`
- Purpose: declares a shared/per-connection state manager for SQLite virtual table modules. It separates per-connection active/savepoint state from committed cross-connection state stored in `CommittedStateManager`.
- Important symbols: `ModuleStateManagerBase`, nested `PerVtabState`, `OnCreate`, `OnConnect`, `OnDestroy`, transaction/savepoint hooks, `GetStateByName`, and templated `ModuleStateManager<Module>` which type-erases `Module::State` into `void`.
- Dependencies: `base::FlatHashMap` for name lookup and `CommittedStateManager` for committed state sharing across connections/databases.
- Integration role: intended to be embedded in module context objects and called from SQLite module lifecycle callbacks (`Create`, `Connect`, `Destroy`, savepoint hooks). `PerVtabState*` is stored in each vtab instance.
- Risks: correctness depends on strict pairing with SQLite lifecycle callbacks and on `CommittedStateManager` outliving managers. The interface is type-erased, so mismatched `Module::State` use would be a hard cast bug.
- Study notes: this header documents the contract well, but implementation details for commit/rollback semantics live elsewhere; the key design point is “local mutable state + shared committed snapshot”.

## `sources/perfetto/src/trace_processor/sqlite/module_state_manager_unittest.cc`
- Purpose: tests the cross-connection cold-attach behavior of `ModuleStateManagerBase` against shared committed state.
- Important symbols: `TestStateManager` exposes protected lifecycle methods; `Payload` plus `MakeErasedPayload` simulate module-owned state; `kArgvVt` provides SQLite-style module argv.
- Dependencies: `CommittedStateManager`, `ModuleStateManagerBase`, `gtest/gmock`, and `base::ignore_result`.
- Integration role: validates the intended database-level sharing model where one connection commits module state and another later connects to the same vtab name.
- Risks covered: peer state must be invisible before commit, absent after rollback, null for unknown names, and cached/idempotent on repeated `OnConnect`.
- Study notes: tests focus narrowly on connection attach semantics, not savepoints or destroy/recreate edge cases.

## `sources/perfetto/src/trace_processor/sqlite/scoped_db.h`
- Purpose: central RAII wrappers for SQLite raw handles used across trace processor SQLite code.
- Important symbols: `ScopedDb`, `ScopedStmt`, `ScopedSqliteString`, and `FreeSqliteString`.
- Dependencies: SQLite C API and `base::ScopedResource` from `perfetto/ext/base/scoped_file.h`.
- Integration role: gives uniform ownership for `sqlite3*`, `sqlite3_stmt*`, and strings returned by SQLite APIs such as `sqlite3_expanded_sql`.
- Risks: `ScopedStmt` explicitly disables close-result checking (`CheckClose=false`), so finalize failures are intentionally ignored; this matches SQLite cleanup style but can hide unusual shutdown errors.
- Study notes: this file is small but foundational because most higher-level wrappers rely on these aliases instead of managing raw SQLite resources directly.

## `sources/perfetto/src/trace_processor/sqlite/sql_source.cc`
- Purpose: implements SQL provenance tracking, rewrite application, substring extraction, and traceback generation for user-visible SQL errors.
- Important symbols/configuration: `GetLineAndColumnForOffset`, `SqlContextAndCaretPos`, factory constructors like `FromExecuteQuery` and `FromMacroExpansion`, `AsTracebackForSqliteOffset`, `RewriteAllIgnoreExisting`, `Node::{AsTraceback,Substr,RewrittenOffsetToOriginalOffset}`, and `Rewriter::{Rewrite,Build}`. Compile-time guard rejects SQLite versions older than `3.41.2`.
- Dependencies: SQLite for error-offset compatibility, Perfetto logging/check macros, and string helpers like `base::StackString`.
- Integration role: used by `SqliteConnection` to attach source-aware stack frames to prepare/step errors; also supports macro/rewriter pipelines that transform SQL while preserving origin.
- Risks: offset mapping inside rewrites deliberately collapses any interior offset to rewrite start, which is pragmatic but lossy. Rewriter correctness depends on monotonic, non-overlapping rewrites and no crossing of existing rewrite boundaries. Substring logic around partial rewrite overlap is subtle and invariant-heavy.
- Study notes: the core mental model is a tree of `Node` rewrites plus a cached rewritten SQL string only when rewrites exist, avoiding unnecessary copies for unrewritten sources.

## `sources/perfetto/src/trace_processor/sqlite/sql_source.h`
- Purpose: public declaration of the `SqlSource` abstraction and its nested rewrite tree model.
- Important symbols: `SqlSource`, nested `Node`, nested `Rewrite`, nested `Rewriter`, factory constructors for different SQL origins, `AsTraceback`, `Substr`, `RewriteAllIgnoreExisting`, `IsRewritten`, `RewrittenOffsetToOriginalOffset`, and `RewriteForOriginalOffset`.
- Dependencies: standard containers plus Perfetto logging; no SQLite dependency in the header itself.
- Integration role: provides the API consumed by SQL execution and SQL transformation layers to preserve source context through rewrites and nested macro expansions.
- Risks: the API encodes several non-obvious invariants, especially `rewrites.empty() iff rewritten_sql_storage unset` and rewrite offset semantics. Misuse of `Rewriter` ordering rules would trigger checks, not graceful recovery.
- Study notes: the header comments are unusually valuable; they explain the rewrite tree with concrete SQL examples and are the best guide to intended semantics.

## `sources/perfetto/src/trace_processor/sqlite/sql_source_unittest.cc`
- Purpose: exercises traceback formatting, substring semantics, full rewrites, nested rewrites, re-rewrites, and rewrite/substr interactions.
- Important coverage: factories, `Substr`, `RewriteAllIgnoreExisting`, plain `Rewriter`, nested rewrite trees, partial substring extraction through nested rewrites, and subsequent rewriting of already-rewritten SQL.
- Dependencies: `SqlSource` and `gtest/gmock`.
- Integration role: acts as executable specification for error-frame text formatting and for offset propagation across transformations.
- Risks covered: nested tracebacks can regress easily because expected strings encode exact line/column/caret placement. Tests also protect invariants around “fully expanded statement” headers and partial rewrite slicing.
- Study notes: these tests are the clearest source for expected user-facing behavior; reading them alongside `sql_source.cc` is the fastest way to understand the model.

## `sources/perfetto/src/trace_processor/sqlite/sqlite_connection.cc`
- Purpose: implements a higher-level wrapper around a single SQLite connection, including initialization, connection forking, statement preparation, function/module registration, hooks, and error reporting.
- Important symbols/configuration: `EnsureSqliteInitialized`, `InitializeSqlite`, `GetErrorOffsetDb`, `kSqliteOpenFlags`, constructor lookaside tuning via `SQLITE_DBCONFIG_LOOKASIDE`, `PrepareStatement`, registration helpers, commit/rollback hook setters, and `PreparedStatement::{Step,sql}`.
- Dependencies: SQLite C API, `SqliteDatabase` for shared memdb URI, `ScopedDb/ScopedStmt`, `SqlSource`, Perfetto status/logging/metatrace, and optional `sqlite3_percentile_init` behind `PERFETTO_TP_PERCENTILE`.
- Integration role: primary execution bridge between trace processor and SQLite. It turns provenance-aware `SqlSource` into prepared statements and exposes registration points for user-defined SQL functions and vtab modules.
- Risks: global SQLite init is forced through a static lambda because standalone builds use `SQLITE_THREADSAFE=0`; external embedders may initialize SQLite differently, and the code explicitly tolerates `SQLITE_MISUSE` from `sqlite3_config`. The connection assumes single-threaded use and disables SQLite mutexes. Lookaside sizing is a fixed memory/perf tradeoff per connection.
- Study notes: two notable design choices are shared memdb URIs for forked connections and traceback-rich error statuses assembled at both prepare time and step time.

## `sources/perfetto/src/trace_processor/sqlite/sqlite_connection.h`
- Purpose: declares the SQLite connection wrapper and its nested prepared-statement wrapper.
- Important symbols: `SqliteConnection`, nested `PreparedStatement`, callback typedefs for scalar/aggregate/window functions, `CreateConnectionToNewDatabase`, explicit constructor from shared `SqliteDatabase`, `Fork`, `PrepareStatement`, registration/unregistration APIs, module registration, and commit/rollback hook APIs.
- Dependencies: SQLite, `base::Status`, `ScopedDb`, `ScopedSqliteString`, and `SqlSource`.
- Integration role: public façade for SQLite use inside trace processor, abstracting raw C APIs behind RAII and status-returning methods.
- Risks: move operations are deleted, so ownership/lifetime is intentionally rigid. Comments note that forked connections share only underlying storage, not per-connection registrations or module state.
- Study notes: this header plus `sqlite_connection.cc` define the contract around shared-database/multiple-connection behavior; it is important for understanding module state sharing work elsewhere.

## `sources/perfetto/src/trace_processor/sqlite/sqlite_database.h`
- Purpose: lightweight logical handle for a shared in-memory SQLite database, implemented as a stable memdb URI string.
- Important symbols/configuration: `SqliteDatabase`, `shared_filename()`, and `NextDatabaseId()` backed by a relaxed `std::atomic<uint64_t>`.
- Dependencies: `base::Uint64ToHexStringNoPrefix`.
- Integration role: lets multiple `SqliteConnection` instances attach to the same SQLite memdb backing store by opening the same URI.
- Risks: the object itself holds no DB state; callers must ensure its lifetime covers any connection still using its URI. Uniqueness relies on monotonic process-local IDs, not cross-process coordination.
- Study notes: this is intentionally minimal; the actual backing-store lifecycle is delegated to SQLite’s memdb VFS.

## `sources/perfetto/src/trace_processor/sqlite/sqlite_utils.cc`
- Purpose: implements SQLite argument/type utilities, schema inspection helpers, and friendly error construction.
- Important symbols: internal `ToExpectedTypesString`, `SqliteTypeToSqlValueType`, `InvalidArgumentTypeError`, `ExtractArgument`, `GetColumnsForTable`, `SqliteTypeToFriendlyString`, `CheckArgCount`, `ExtractStringArg`, `TypeCheckSqliteValue`, `MissingArgumentError`, and `ToInvalidArgumentError`.
- Dependencies: SQLite, Perfetto `SqlValue`, `base::Status/StatusOr`, string helpers, and RAII statement wrapper.
- Integration role: shared support layer for SQLite function/vtab code needing argument validation and table schema introspection.
- Risks: `GetColumnsForTable` maps only a curated set of SQLite type names; unknown or custom affinities fail hard. It uses string interpolation into `pragma_table_info("%s")`, which is controlled here by truncation and quote wrapping but still worth scrutinizing if table names become user-derived.
- Study notes: the utilities are opinionated toward Perfetto’s `SqlValue` type system, not generic SQLite affinity semantics.

## `sources/perfetto/src/trace_processor/sqlite/sqlite_utils.h`
- Purpose: declares macros and inline helpers for SQLite vtab/function implementations plus the utilities implemented in `sqlite_utils.cc`.
- Important symbols/configuration: `SQLITE_RETURN_IF_ERROR`, `SQLITE_ASSIGN_OR_RETURN`, `MovePointer<T>`, `kSqliteStatic`, `kSqliteTransient`, `SqliteValueToSqlValue`, `SqlValueToString`, `SetError` overloads, `ReturnNullFromFunction`, `ReturnVoidFromFunction`, `ValidateFunctionArguments`, `SqlValueTypeToSqliteTypeName`, and templated `ExtractArgument`/`InvalidArgumentTypeError`.
- Dependencies: SQLite, Perfetto status/logging/macros, `SqlValue`, and `sqlite_result` bindings.
- Integration role: header-only convenience layer for implementing safe, consistent SQLite extension code throughout trace processor.
- Risks: `SqliteValueToSqlValue` has no explicit `SQLITE_NULL` case, so callers must understand default `SqlValue` null semantics from `basic_types.h`. `ValidateFunctionArguments` assumes equality-only constraints for argument columns and mutates `sqlite3_index_info` in place.
- Study notes: `MovePointer` exists specifically because SQLite owns pointer-passing lifetimes, so move-only state must be wrapped to survive API boundaries.

## `sources/perfetto/src/trace_processor/sqlite/sqlite_utils_unittest.cc`
- Purpose: unit-tests schema extraction from SQLite tables.
- Important symbols: `GetColumnsForTableTest` fixture, in-memory SQLite setup, `PrepareValidStatement`, `RunStatement`, and tests for valid input, unknown column type, and unknown table name.
- Dependencies: raw SQLite API, `ScopedDb/ScopedStmt`, `sqlite::utils::GetColumnsForTable`, and status matchers.
- Integration role: regression coverage for the utility most likely to encounter real schema drift or malformed input.
- Risks covered: ensures unsupported types and absent tables fail with errors instead of crashing.
- Study notes: tests are intentionally narrow; they do not cover table-valued-function name stripping beyond the implementation path in `GetColumnsForTable`.

## `sources/perfetto/src/trace_processor/sqlite/sqlite_vtable_benchmark.cc`
- Purpose: microbenchmark for SQLite virtual table overhead under an intentionally idealized vtable implementation.
- Important symbols/configuration: `IsBenchmarkFunctionalOnly`, argument shapers `SizeBenchmarkArgs`/`BenchmarkArgs`, `VtabContext`, `BenchmarkCursor`, `CreateDbAndRegisterVtable`, and benchmarks `BM_SqliteStepAndResult` and `BM_SqliteCountOne`.
- Dependencies: Google Benchmark, SQLite, `ScopedDb/ScopedStmt`, and Perfetto logging/compiler annotations.
- Integration role: measures upper-bound vtable path costs such as stepping and column extraction, not real trace-processor table behavior.
- Risks: benchmark is synthetic and may overstate achievable production performance because it uses prefilled batches and minimal logic. Environment variable `BENCHMARK_FUNCTIONAL_TEST_ONLY` changes the workload dramatically.
- Study notes: useful for understanding expected overheads of `xNext`/`xColumn` interaction and why batch-oriented implementations matter.

## `sources/perfetto/src/trace_processor/storage/BUILD.gn`
- Purpose: GN target definition for the `storage` source set.
- Important configuration: target name `storage`, sources `metadata.h`, `stats.h`, `trace_storage.cc`, `trace_storage.h`, and dependencies on shared base, public trace-processor headers, containers, dataframe core, tables, and types.
- Dependencies: GN imports `perfetto.gni`; downstream compilation depends on generated table infrastructure.
- Integration role: packages trace storage core into a reusable build target consumed elsewhere in trace processor.
- Risks: adding storage features usually implies touching deps here when new table/type modules are required; otherwise link/include failures follow.
- Study notes: the target is lean because many table definitions are generated and pulled in transitively from `../tables`.

## `sources/perfetto/src/trace_processor/storage/metadata.h`
- Purpose: compile-time registry of metadata keys, scopes, key cardinalities, and value types used by trace storage/SQL metadata surfaces.
- Important symbols/configuration: macro lists `PERFETTO_TP_METADATA_SCOPES`, `PERFETTO_TP_METADATA`, `PERFETTO_TP_METADATA_KEY_TYPES`; enums `KeyType`, `Scope`, `KeyId`; arrays `kNames`, `kKeyTypes`, `kValueTypes`, `kScopes`, `kKeyTypeNames`, `kScopeNames`.
- Dependencies: `Variadic` type system and compiler pragmas to suppress variadic-macro warnings.
- Integration role: single-source-of-truth manifest from which code can map metadata IDs to names, types, and scope semantics.
- Risks: macro-driven registries are easy to extend consistently but hard to refactor safely; enum order is ABI-like inside the process because arrays are indexed by enum ordinal.
- Study notes: scope classification comments are important because merged multi-machine/multi-trace semantics are encoded here, not inferred dynamically.

## `sources/perfetto/src/trace_processor/storage/stats.h`
- Purpose: compile-time registry for trace/import analysis statistics, including metadata such as severity, source, scope, and human descriptions.
- Important symbols/configuration: huge `PERFETTO_TP_STATS` macro list; enums `Type`, `Severity`, `Source`, `Scope`, `KeyIDs`; arrays `kNames`, `kTypes`, `kSeverities`, `kSources`, `kScopes`, `kDescriptions`; scope macros similar to metadata.
- Dependencies: standard headers only; semantic consumers live elsewhere.
- Integration role: drives the stats table schema/meaning and user-facing reporting of parse errors, data loss, informational counters, and trace-quality diagnostics.
- Risks: ordinal stability matters because all property arrays are parallel. The file is large and comment-rich, so inconsistent edits can easily desynchronize descriptions or intended severity/scope from actual usage. Some comments note temporary severity downgrades and global-scope compromises.
- Study notes: this file is more data manifest than algorithmic code; read it as a taxonomy of trace processor failure/reporting modes.

## `sources/perfetto/src/trace_processor/storage/trace_storage.cc`
- Purpose: implements storage initialization/destruction and SQL stats logging helpers.
- Important symbols: `TableInitParams`, `table_init_params` template that derives per-table schema metadata from `tables::AllTables`, static `kTableInitParams`, `TraceStorage` constructor/destructor, and `TraceStorage::SqlStats::{RecordQueryBegin,RecordQueryFirstNext,RecordQueryEnd}`.
- Dependencies: dataframe specs, generated table metadata headers, `Variadic`, `StringPool`, and `base::variant_index`.
- Integration role: constructs all table `Dataframe` instances into manual aligned storage in a compact loop, avoiding template-instantiation bloat; also interns variadic type names for later lookup.
- Risks: manual placement-new/destructor logic requires table count and layout invariants to stay aligned with `tables::AllTables`. `SqlStats` uses a bounded deque and silently drops late timing updates for evicted rows.
- Study notes: the notable implementation choice is type-erased contiguous table storage rather than a field-per-table member layout.

## `sources/perfetto/src/trace_processor/storage/trace_storage.h`
- Purpose: central in-memory storage class for trace processor, exposing interned strings, generated tables, auxiliary side stores, and helper structures.
- Important symbols/configuration: type aliases (`UniquePid`, `TrackId`, etc.), `TraceStorage`, nested `VirtualTrackSlices`, nested `SqlStats`, many typed table accessors, ETM/HPROF side-channel storage, aligned `tables_storage_`, and variadic type-id mapping helpers.
- Dependencies: string pool, generated table forward declarations, `dataframe::Dataframe`, `TraceBlobView`, `Variadic`, stats metadata, and assorted Perfetto container/types headers.
- Integration role: serves as the durable columnar backing store for parsed trace state and query-visible tables. Generated table types are accessed through reinterpret-casts into manually managed storage.
- Risks: the API surface is very large and tightly coupled to generated tables. Manual storage with `reinterpret_cast` depends on `tables::AllTables` ordering and dataframe-compatible layout. `VirtualTrackSlices::FindRowForSliceId` uses `lower_bound`, implying `slice_ids_` must stay sorted by insertion pattern for correctness.
- Study notes: this header is the schema hub for trace processor internals; most higher-level trackers/parsers eventually write through one of these accessors.

## `sources/perfetto/src/trace_processor/storage_minimal_smoke_test.cc`
- Purpose: end-to-end smoke tests for `TraceProcessorStorage` parsing and JSON export.
- Important symbols: `JsonStringOutputWriter`, `StorageMinimalSmokeTest`, and tests `GraphicEventsIgnored`, `SystraceReturnsError`, and `TrackEventsImported`.
- Dependencies: file utilities, JSON export/parsing helpers, `TraceProcessorStorage::CreateInstance`, and test data files under `test/data`.
- Integration role: validates that a minimally configured storage-backed trace processor can parse real inputs, reject unsupported systrace HTML, and export JSON with expected event counts.
- Risks: assertions are intentionally coarse-grained, so they catch broad regressions but not schema/details drift. Test behavior depends on external fixture files not shown here.
- Study notes: useful for understanding high-level integration boundaries: parse bytes, call `NotifyEndOfFile`, then export/query results.

## `sources/perfetto/src/trace_processor/tables/BUILD.gn`
- Purpose: GN build definition for generated trace-processor table code and the thin `tables` source set.
- Important configuration: source set `tables` includes `macros_internal.h`, depends on default deps and dataframe core, and publicly depends on generated target `:tables_python`. `perfetto_tp_tables("tables_python")` generates code/docs from multiple `*_tables.py` schema sources.
- Dependencies: `perfetto_tp_tables.gni`, `test.gni`, and the listed Python table schema inputs.
- Integration role: this is the generation entry point for the table types consumed heavily by `TraceStorage`.
- Risks: generated code shape/order is upstream of storage layout assumptions. Any schema-file reordering or generator behavior change can ripple into `tables::AllTables`, `kTableCount`, and dataframe initialization.
- Study notes: despite the target name, `tables_python` is not runtime Python; it is build-time schema generation feeding C++ table definitions and docs.
