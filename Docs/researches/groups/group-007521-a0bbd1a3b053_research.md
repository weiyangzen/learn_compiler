## `sources/perfetto/src/trace_processor/perfetto_sql/engine/dataframe_module.h`
Purpose: declares the SQLite virtual table adapter for `dataframe::Dataframe`, exposing Perfetto dataframe-backed tables to SQLite queries.

- Important symbols:
  - `DataframeModule`: `sqlite::Module<DataframeModule>` with `kCreateOnly`, read-only, transaction-aware.
  - `State`: owns or references a `dataframe::Dataframe`; tracks `named_indexes`.
  - `Context`: `ModuleStateManager` wrapper plus `temporary_create_state` handoff used during `CREATE VIRTUAL TABLE`.
  - `SqliteValueFetcher`: bridges SQLite constraint values into dataframe cursor/filter APIs; fixed `std::array<sqlite3_value*, 16>` suggests a hard cap for iterator-backed inputs handled here.
  - `SqliteResultCallback`: converts dataframe cells back into SQLite result types.
  - `Vtab`/`Cursor`: retain per-table state, best-index metadata, ID-column index, and active dataframe cursor.
- Dependencies: dataframe cursor/spec APIs, SQLite binding helpers, and `sqlite::ModuleStateManager` for transactional state/versioning.
- Integration role: central storage adapter used by `PerfettoSqlConnection` for static tables and `CREATE PERFETTO TABLE` materializations; also supports SQL-managed index names.
- Risks:
  - Header shows fixed-size fetcher storage (`16`) without visible guard here.
  - State can be owning or non-owning; callers must respect dataframe lifetime.
  - Index bookkeeping is name-based and separate from SQLite schema objects.
- Study notes: actual filtering, index selection, and row materialization behavior live in the `.cc` implementation not shown here.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection.cc`
Purpose: main execution engine for PerfettoSQL. It parses mixed PerfettoSQL/SQLite input, executes Perfetto-specific statements itself, and delegates plain SQLite statements to `SqliteConnection`.

- Important symbols/helpers:
  - `SqliteStmtValueFetcher` / `SqliteStmtValueViewFetcher`: read SQLite row values into dataframe builders; the “view” variant maps blobs to null for validation.
  - `IncrementCountForStmt`: execution accounting, with special suppression rules for fake/ignored outputs.
  - `AddTracebackIfNeeded`: prepends `SqlSource` traceback once.
  - Schema/type helpers: `ValidateAndGetEffectiveSchema`, `GetColumnNamesFromSelectStatement`, `ArgumentTypeToDataframeType`, `GetTypesFromSelectStatement`, `CreateDataframeFromSqliteStatement`.
  - Constructor registers built-in vtab modules: `runtime_table_function`, `__intrinsic_static_table_function`, `__intrinsic_dataframe`, and creates `perfetto_tables`.
  - Execution core: `Execute`, `ExecuteUntilLastStatement`, `ExecuteUntilLastStatementImpl`, `ProcessFrame`, `ResolveExtensionStatement`.
  - PerfettoSQL handlers: `ExecuteCreateFunction`, `ExecuteCreateTable`, `ExecuteCreateView`, `ExecuteCreateMacro`, `ExecuteCreateIndex`, `ExecuteDropIndex`, `ExecuteInclude`.
  - Include pipeline: `IncludePackageImpl`, `IncludeModuleImpl`, `PushIncludeFrame`, `IsKeyOnIncludeStack`.
  - Function safety: `RegisterLegacyRuntimeFunction`, `EnableSqlFunctionMemoization`, `RegisterFunctionAndAddToRegistry`, `GetFunctionContextOrNull`, `IsIntrinsicFunction`.
- Dependencies: parser (`PerfettoSqlParser`), database-shared state (`PerfettoSqlDatabase`), SQLite bindings, dataframe builders, module state managers, module registries, and metatrace instrumentation.
- Integration role:
  - Orchestrates end-to-end execution for user SQL.
  - Converts `CREATE PERFETTO TABLE` into dataframe materialization + intrinsic vtab creation.
  - Converts `CREATE PERFETTO FUNCTION ... RETURNS TABLE` into runtime table-function vtabs.
  - Shares macro/package/include state across forked connections via `PerfettoSqlDatabase`.
- Risks:
  - `CREATE PERFETTO TABLE` and runtime table-function replacement are noted as non-atomic drop/create flows.
  - Include correctness depends on explicit stack discipline and poison propagation.
  - Security-sensitive intrinsic-vs-managed function distinction is enforced manually via `fn_registry_`; misuse would risk type confusion.
  - View validation deliberately treats blobs as nulls under extra checks, which may hide some type mismatches.
- Study notes:
  - The execution stack replaces recursive include execution with iterative frames (`kRoot`, `kInclude`, `kWildcard`).
  - Dummy SQL rewriting preserves statement tracebacks after PerfettoSQL side effects are handled outside SQLite.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection.h`
Purpose: public API and internal structure definition for the PerfettoSQL connection/execution engine.

- Important symbols:
  - `ExecutionStats` / `ExecutionResult`: expose last-statement metadata and stepped `PreparedStatement`.
  - `Initializer`: batched startup registration payload for tables, table functions, modules, scalar/aggregate/window functions.
  - `Transaction`: RAII `BEGIN`/`COMMIT`.
  - `RegisterVirtualTableModule` overloads: non-owning and SQLite-owned context registration; auto-registers `ModuleStateManagerBase` contexts for commit/rollback callbacks.
  - `RegisterFunctionArgs`: carries name/argc/determinism and crucial `is_intrinsic` safety bit.
  - Templated `RegisterFunction`, `RegisterAggregateFunction`, `RegisterWindowFunction`, and registration builder helpers at file end.
  - Internal execution-frame model: `FrameType`, `FrameResult`, `ExecutionFrameAux`, `ExecutionFrame`.
  - Registries: `intrinsic_function_registry_`, `fn_registry_`, `virtual_module_state_managers_`.
- Dependencies: SQLite connection/module abstractions, parser types, dataframe/static/runtime table-function modules, package/module utilities, hash containers.
- Integration role: defines the boundary between higher-level trace processor setup and the lower-level SQLite-backed execution runtime.
- Risks:
  - Caller must set `is_intrinsic` correctly when registering functions; default is conservative but mistakes would affect replacement/memoization safety.
  - `SqliteRegisteredObjectCount()` depends on runtime counters staying in sync with registrations.
  - Connection shares database-scoped state but owns per-connection SQLite/function/module state, so fork behavior matters.
- Study notes: comments are unusually strong and document key invariants, especially around include execution, context downcasting, and parser caching.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection_benchmark.cc`
Purpose: microbenchmarks for `PerfettoSqlConnection::Execute()` overhead and nested execution behavior.

- Important symbols:
  - `BM_Connection_Execute_TrivialSelect`: measures minimal dispatch cost for plain `SELECT 1`.
  - `BM_Connection_Execute_NestedFunction`: exercises re-entrant execution through a SQL-defined function.
  - `BM_Connection_Execute_PerfettoSqlExtension`: exercises the non-plain-SQLite path via `CREATE OR REPLACE PERFETTO TABLE`.
- Dependencies: Google Benchmark, `StringPool`, `SqlSource`, `PerfettoSqlConnection`.
- Integration role: protects performance-sensitive execution-stack/parser-path changes from regressions.
- Risks:
  - Benchmarks are narrow and synthetic; they do not cover include handling, macros, or shared database contention.
  - Copyright year `2026` indicates very recent addition; surrounding infra assumptions may still be settling.
- Study notes: comments explicitly tie these benchmarks to removal of an older fast path and to `SmallVector` depth behavior.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection_unittest.cc`
Purpose: smoke/regression tests for PerfettoSQL connection behavior, especially parser/execution semantics and include handling.

- Important coverage areas:
  - SQL-defined scalar functions, table functions, replace/duplicate behavior.
  - `CREATE PERFETTO TABLE`/`VIEW`, schema validation, type mismatch, empty/null column handling, drop behavior.
  - Macros and macro replacement.
  - Include semantics: wildcard/module include, poisoning, retry behavior, traceback preservation, cycle detection, package re-registration guards.
  - Delegating function error cases.
  - Package-prefix behavior via `sql_modules::IsPackagePrefixOf` and `FindPackageForModule`.
- Dependencies: gTest/gMock, status matchers, `SqlSource`, `sql_modules`, and `PerfettoSqlConnection`.
- Integration role: documents intended user-visible errors and guards many subtle control-flow rules added in the engine/database layers.
- Risks:
  - Tests are mostly smoke tests; they do not prove concurrency behavior of `TryClaimInclude`.
  - They validate messages with substrings/endings, so wording is part of compatibility pressure.
- Study notes: `CreateTestPackage` uses `string_view` bodies backed by static string literals; that lifetime requirement is explicitly called out.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_database.cc`
Purpose: implements database-scoped shared state for all `PerfettoSqlConnection` instances attached to the same underlying SQLite database.

- Important symbols:
  - `RegisterPackage`: rejects registration if any incoming module key is already included/poisoned; also rejects package-prefix clashes across different package names.
  - `FindPackageForModule`: resolves owning package by prefix match.
  - Include synchronization: `TryClaimInclude`, `ReleaseClaimSuccess`, `ReleaseClaimPoisoned`, `ReleaseClaimTransient`.
  - `IncludeClaim`: movable RAII holder that automatically releases transient claims if not finalized.
- Dependencies: `SqliteDatabase`, `StringPool`, `sql_modules`, `std::mutex`/`condition_variable`.
- Integration role: provides cross-connection sharing for packages, macros, committed vtab state, and include de-duplication/poisoning.
- Risks:
  - `TryClaimInclude` blocks on per-key in-flight imports; same-connection cycles must be prevented at the caller or deadlock.
  - Prefix-based package lookup assumes `RegisterPackage`’s clash prevention remains correct.
  - Poison reason strings become persistent shared state for later retries.
- Study notes: thread-safety analysis is explicitly suppressed on `TryClaimInclude` because of `unique_lock` limitations, not because locking is intentionally absent.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_database.h`
Purpose: declares the shared database object underlying forked PerfettoSQL connections.

- Important symbols:
  - Shared registries: `packages_`, `macros_`, `committed_dataframes_`, `committed_runtime_table_functions_`, `committed_static_table_functions_`.
  - `IncludeClaim` and `IncludeClaimResult`: encode the single-owner lifecycle of an include slot.
  - Test helpers: `IsModuleIncluded`, `IsModulePoisoned`.
- Dependencies: thread annotations, committed-state manager, parser macro type, SQLite database wrapper, package utilities.
- Integration role: separates connection-local execution state from database-global state, enabling multiple connections over one logical PerfettoSQL database.
- Risks:
  - API contract requires callers to finalize include claims exactly once semantically; destructor only performs transient release.
  - Include cycle detection is intentionally not handled here; callers must walk execution stacks.
- Study notes: comments are the main specification for include semantics and should be read alongside `perfetto_sql_connection.cc`.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/runtime_table_function.cc`
Purpose: implements SQLite virtual tables for runtime-defined SQL table functions (`CREATE PERFETTO FUNCTION ... RETURNS TABLE ... AS ...`).

- Important symbols:
  - `CreateTableStrFromState`: synthesizes SQLite schema from return values plus hidden input columns and hidden `_primary_key`.
  - `Create`/`Connect`: declare schema and bind persistent state via `ModuleStateManager`.
  - `BestIndex`: validates only hidden argument-column constraints via `sqlite::utils::ValidateFunctionArguments`; output constraints are ignored.
  - `Open`/`Close`: reuse a prepared statement when possible.
  - `Filter`: prepares or resets the SQL body, binds function arguments with `MaybeBindArgument`, then delegates stepping to `Next`.
  - `Column`: exposes result columns directly, argument columns as `NULL`, and primary key as `next_call_count`.
- Dependencies: `PerfettoSqlConnection`, SQLite utils/bindings, function prototype utilities, module state manager, metatrace.
- Integration role: turns SQL-defined table functions into SQLite vtabs that execute nested SQL on demand.
- Risks:
  - BestIndex intentionally ignores output-column constraints, so some queries may be less efficient.
  - Hidden input columns return `NULL`, not original argument values; SQL introspection on those columns may surprise callers.
  - Primary key is synthetic call-count-based state, not sourced from SQL body.
- Study notes: statement reuse is per-vtab/cursor and relies on reset+clear-bindings discipline.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/runtime_table_function.h`
Purpose: declares the runtime table-function virtual table module and its state layout.

- Important symbols:
  - `State`: stores owning connection pointer, SQL definition, parsed prototype, return schema, and optional `temporary_create_stmt`.
  - Column helpers: `IsReturnValueColumn`, `IsArgumentColumn`, `IsPrimaryKeyColumn`, `TotalColumnCount`.
  - `Context`: `ModuleStateManager` plus `temporary_create_state`.
  - `Vtab`: persistent state plus optional reusable prepared statement.
  - `Cursor`: active prepared statement, EOF bit, and synthetic row counter.
- Dependencies: parser `FunctionPrototype`, SQLite module abstractions, `SqlSource`, `SqliteConnection`, SQL argument utilities.
- Integration role: schema contract shared by `PerfettoSqlConnection` and the runtime table-function implementation.
- Risks:
  - `connection` is non-owning.
  - Table schema layout is partly implicit: return columns, hidden args, then hidden PK.
- Study notes: savepoint/release/rollback methods forward directly into `ModuleStateManager`, so transactional visibility is important.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/static_table_function_module.cc`
Purpose: implements SQLite virtual tables for built-in/static C++ table functions.

- Important symbols:
  - `ToSqliteCreateTableType` and `CreateTableStmt`: map dataframe storage spec into SQLite table declaration, adding hidden arg columns and `_auto_id` PK.
  - `Create`/`Connect`: create vtab schema from `StaticTableFunction::CreateSpec()`.
  - `BestIndex`: validates hidden argument constraints and increments `best_idx_num`; no deeper planning shown.
  - `Open`/`Filter`/`Column`: create function cursor, convert SQLite values to `SqlValue`, run the function, and expose dataframe output via `DataframeModule::SqliteResultCallback`.
- Dependencies: plugin registration `StaticTableFunction`, dataframe specs, SQLite utils/bindings, `DataframeModule` result visitor, metatrace.
- Integration role: adapts plugin-provided static table functions into the same SQLite query surface as runtime functions and dataframes.
- Risks:
  - Hidden argument columns are returned as `NULL`, matching runtime-table-function behavior.
  - `CreateTableStmt` maps only a limited set of dataframe storage types; others fatal.
  - `BestIndex` returns `SQLITE_CONSTRAINT` on invalid argument use, which comment notes produces cryptic user errors.
- Study notes: actual function execution is fully delegated to `StaticTableFunction::Cursor::Run` and dataframe output.

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/static_table_function_module.h`
Purpose: declares the static table-function virtual table adapter.

- Important symbols:
  - `State`: owns a `std::unique_ptr<StaticTableFunction>`.
  - `Context`: `ModuleStateManager` plus create-time state shuttle.
  - `Vtab`: tracks function pointer, transactional state handle, output/arg counts, and `best_idx_num`.
  - `Cursor`: owns plugin cursor, current row index, and argument `SqlValue` buffer.
- Dependencies: `basic_types.h` for `SqlValue`, plugin `registration.h`, `DataframeModule`, SQLite module/binding helpers.
- Integration role: the declaration-side mirror of the `.cc` adapter used by `PerfettoSqlConnection` during initialization of intrinsic/static table functions.
- Risks:
  - Non-owning `function` pointer in `Vtab` depends on state manager lifetime.
  - Transaction support again relies on external state-manager callbacks rather than local logic.
- Study notes: this module is `kCreateOnly`, so instances are created explicitly rather than dynamically overloaded.

## `sources/perfetto/src/trace_processor/perfetto_sql/generator/BUILD.gn`
Purpose: GN build definition for the structured-query generator library and its tests.

- Important configuration:
  - `source_set("generator")` builds `structured_query_generator.{cc,h}`.
  - Depends on Perfetto proto targets, SQLite trace-processor code, tokenizer, and base/protozero support.
  - `perfetto_cc_proto_descriptor("gen_cc_perfetto_sql_descriptor")` emits the SQL proto descriptor artifact.
  - `perfetto_unittest_source_set("unittests")` builds `structured_query_generator_unittest.cc` with gTest, text-to-proto, and descriptor dependencies.
- Integration role: isolates generator code as its own library with protobuf descriptor/test support.
- Risks: build graph shows protobuf and tokenizer coupling; any schema/tokenizer changes likely affect generator behavior directly.
- Study notes: no ABI/tooling tricks beyond descriptor generation are visible here.

## `sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator.cc`
Purpose: converts `PerfettoSqlStructuredQuery` protobufs into SQL/PerfettoSQL strings, while collecting referenced modules, preambles, and shared-query materializations.

- Important symbols/flow:
  - `GetPreambleAndSql`: tokenizes raw SQL and splits “all but last statement” from the final statement.
  - `IndentLines`: formatting helper for generated SQL.
  - `QueryState`: tracks root/shared/nested query instances, parent linkage for cycle detection, generated unique table/CTE names, and final SQL.
  - `GeneratorImpl::Generate`: expands all states, optionally inlines shared queries as CTEs, and special-cases root wrappers that only add operations around `inner_query`.
  - `GenerateImpl`: dispatches query source kinds and assembles `SELECT/FROM/WHERE/GROUP BY/ORDER BY/LIMIT/OFFSET`.
  - Source generators: `Table`, `SimpleSlices`, `SqlSource`, `TimeRange`, `IntervalIntersect`, `FilterToIntervals`, `Join`, `Union`, `AddColumns`, `CreateSlices`, `CounterIntervals`, `FilterIn`, `ReferencedSharedQuery`, `NestedSource`.
  - Filter/aggregation helpers: `SingleFilter`, `Filters`, `ExperimentalFilterGroup`, `GroupBy`, `OrderBy`, `SelectColumnsAggregates`, `SelectColumnsNoAggregates`, `OperatorToString`, `AggregateToString`.
  - Public entrypoints at bottom: `StructuredQueryGenerator::Generate`, `GenerateById`, `AddQuery`, `ComputeReferencedModules`.
- Dependencies: protozero decoding, generated `structured_query.pbzero.h`, SQL tokenizer, `SqlSource`, base status/hash utilities.
- Integration role:
  - Bridges structured/protobuf query descriptions into textual SQL.
  - Collects transitive module references so callers can `INCLUDE PERFETTO MODULE ...` before executing.
  - Tracks preambles and shared queries separately from the main generated SQL.
- Risks:
  - Many SQL fragments are constructed by string concatenation with little escaping/quoting logic visible here; correctness depends on upstream proto contents being trusted or sanitized.
  - `Join` equality mode appears to use `NestedSource(...)` strings both as FROM sources and as table qualifiers in the join condition; because nested sources resolve to generated table names/CTE names this is intentional, but aliasing subtleties matter.
  - `ValidateUnionColumns` only validates explicitly specified select-column metadata, not actual runtime SQL schemas.
  - `ExperimentalFilterToIntervals` partitioned merge only uses the first partition column for merge, even if multiple are used later for intersection.
- Study notes:
  - Shared-query cycle detection walks parent chain by query id.
  - The generator references required stdlib modules by hardcoded names like `slices.with_context`, `intervals.intersect`, `counters.intervals`.

## `sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator.h`
Purpose: public API for generating SQL from `PerfettoSqlStructuredQuery` protos, with support for shared-query registries and dependency tracking.

- Important symbols:
  - `StructuredQueryGenerator::Query`: summarized shared-query output (`id`, `table_name`, `sql`).
  - `QueryProto`: owned raw proto bytes.
  - `Generate` / `GenerateById`: emit SQL, optionally inlining shared queries.
  - `AddQuery`: registers a shared query by id.
  - `ComputeReferencedModules`, `ComputePreambles`, `referenced_queries`.
- Dependencies: status/status-or, flat hash map, generated structured-query proto header.
- Integration role: caller-facing facade over the generator implementation; stores persistent shared-query/module/preamble state across calls.
- Risks:
  - State is cumulative across calls; referenced modules, preambles, and shared queries are not scoped per generation request.
  - `QueryProto` stores raw bytes, so schema changes require matching decoder logic.
- Study notes: comments make the intended contract explicit: generated SQL assumes referenced modules and shared queries are materialized by the caller unless inlining is requested.
