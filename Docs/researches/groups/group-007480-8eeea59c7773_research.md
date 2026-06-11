## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/perfetto_sql/structured_query_pb2.py`
- Generated protobuf runtime for `PerfettoSqlStructuredQuery`; it validates protobuf runtime version `5.29.0` and registers the serialized descriptor into the default descriptor pool.
- Main schema models a structured SQL AST-like request: source oneof branches include `table`, `sql`, `simple_slices`, `inner_query`, `inner_query_id`, and `interval_intersect`; orthogonal clauses are `filters`, `group_by`, and `select_columns`.
- Important nested types: `Table`, `SimpleSlices`, `Sql`, `IntervalIntersect`, `Filter` with `Operator` enum, `GroupBy` with `Aggregate.Op`, and `SelectColumn`.
- Integration role: this is the wire-format contract consumed elsewhere by trace-processor RPCs for structured-query analysis. Risk/study note: generated code should not be hand-edited; semantic changes must happen in `structured_query.proto`, and oneof/source selection means callers must avoid setting conflicting source fields.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/perfetto_sql/structured_query_pb2.pyi`
- Type stub for `structured_query_pb2.py`; exposes message fields, enum constants, constructor signatures, and repeated/container types for static analysis.
- Clarifies Python-side shapes that are implicit at runtime: repeated scalar/composite containers, mapping-friendly constructors, and recursive references such as `inner_query` and `IntervalIntersect.base`.
- Dependency surface is `google.protobuf` typing helpers plus standard typing aliases; no runtime logic.
- Study note: the stub is the quickest way to understand field names and constructor contracts without decoding the serialized descriptor blob in the generated `.py`.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/trace_processor/metatrace_categories_pb2.py`
- Generated protobuf enum module for `MetatraceCategories`; registers a single enum descriptor after protobuf runtime version validation.
- Exposed categories are bitmask-like values: `QUERY_TIMELINE`, `QUERY_DETAILED`, `FUNCTION_CALL`, `DB`, `API_TIMELINE`, plus `NONE=0` and `ALL=0x1f`.
- Integration role: used by trace-processor RPCs to enable metatracing with selected categories.
- Risk/study note: because values are powers of two with `ALL` as a combined mask, consumers likely treat them as flags rather than mutually exclusive enum states.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/trace_processor/metatrace_categories_pb2.pyi`
- Static typing stub for the metatrace enum module.
- Captures the exported enum class and module-level aliases so typed code can accept either `MetatraceCategories` members or symbolic references.
- No behavior beyond type information.
- Study note: useful mainly for confirming the public names and that `DB`/`ALL` are first-class exported constants.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/trace_processor/trace_processor_pb2.py`
- Generated protobuf runtime for the main trace-processor RPC schema; imports descriptor protos, metatrace categories, and structured-query protos, then registers a large serialized schema.
- Core protocol type is `TraceProcessorRpc`, which multiplexes request/response/error method tags and method-specific payloads in two oneof groups: message `type` (`request`/`response`/`invalid_request`) and `args`/result payloads.
- Important messages/configuration: streaming container `TraceProcessorRpcStream`; query transport (`QueryArgs`, `QueryResult.CellsBatch`); metrics APIs; metatrace enable/disable APIs; reset/config knobs in `ResetTraceProcessorArgs`; SQL package registration; structured-query analysis APIs; `TraceProcessorApiVersion`.
- Risks/study notes: deprecated/reserved method numbers are preserved in the schema, suggesting ABI stability concerns; `CellsBatch` stores typed cell payloads in parallel arrays, so consumers must reconstruct rows carefully and respect `is_last_batch`.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/trace_processor/trace_processor_pb2.pyi`
- Type stub for the trace-processor protobuf module; exposes all message classes, enums, field constants, and constructor signatures.
- Most useful symbols for readers are the RPC method enum, `QueryResult.CellsBatch` layout, `ResetTraceProcessorArgs` option enums, and `AnalyzeStructuredQuery*` message signatures.
- Dependencies are other generated stubs/modules: common descriptor proto, metatrace enum proto, and structured-query proto.
- Study note: this file is much easier than the generated `.py` for understanding the public Python API shape and recursive/nested container types.

## `sources/perfetto/python/perfetto/bigtrace_clickhouse/bigtrace_output_schema.py`
- Small executable script used by ClickHouse to derive a TVF output schema from a SQL query by running it through `TraceProcessor`.
- Important configuration: hard-coded `TraceProcessorConfig(bin_path="/var/lib/clickhouse/user_scripts/trace_processor_shell")`; for each stdin line, it queries, converts to pandas, and emits ClickHouse column definitions as `Tuple(int64_value Nullable(Int64), string_value Nullable(String), double_value Nullable(Float64))`.
- Dependencies are `perfetto.trace_processor.TraceProcessor`, `TraceProcessorConfig`, pandas support via `as_pandas_dataframe()`, and a ClickHouse convention of line-oriented stdin/stdout.
- Risks/study notes: a new `TraceProcessor` is created per input line; exceptions are printed as schema text; column names are interpolated directly into output, so correctness depends on upstream-safe names and ClickHouse parsing expectations.

## `sources/perfetto/python/perfetto/bigtrace_clickhouse/bigtrace_query.py`
- Executable bridge from ClickHouse TVF input to Bigtrace orchestrator gRPC query streaming; it parses stdin rows, issues `stub.Query(...)`, and prints tab-separated result rows.
- Important symbols/config: `USING_MANUAL_OUTPUT_SCHEMA` toggle; `generate_for_udf_output_schema` maps values into generic `(int64,string,double)` tuples, while `generate_for_manual_output_schema` emits raw stringified values; env var `BIGTRACE_ORCHESTRATOR_ADDRESS` selects the server.
- Dependencies: `grpc`, generated orchestrator stubs/protos, and `QueryResultIterator` to reconstruct rows from repeated `QueryResult` batches.
- Risks/study notes: input parsing is brittle (`split("\t")`, manual `\n` stripping, ad hoc parsing of list-like trace strings); string values in UDF schema mode are quoted without escaping; a new gRPC channel is created for each input row.

## `sources/perfetto/python/perfetto/common/exceptions.py`
- Defines a single project-specific exception type, `PerfettoException`.
- Behavior is minimal: constructor forwards the message to `Exception`.
- Integration role: shared error type for Python helpers such as query-result reconstruction.
- Study note: this file is intentionally tiny; use it to distinguish library-level failures from generic Python exceptions.

## `sources/perfetto/python/perfetto/common/query_result_iterator.py`
- Reconstructs row-oriented Python access over trace-processor `QueryResult` protobuf batches, including optional conversion to pandas or polars.
- Important implementation points: `_extract_strings` decodes `string_cells` with UTF-8 `ignore`; constants mirror `QueryResult.CellsBatch.CellType` enum values; `Row` stores dynamic attributes per column; constructor validates final batch marker and cell divisibility.
- Dependencies: `PerfettoException`, optional `numpy`, `pandas`, and `polars`; it consumes batches shaped like `trace_processor.proto` parallel arrays (`cells`, `varint_cells`, `float64_cells`, `string_cells`, `blob_cells`).
- Risks/study notes: `__iter__` returns `self`, so iteration is stateful and single-pass unless a new iterator is built; numpy fast-path assumes per-type payload counts align exactly with cell-type occurrences; non-UTF8 strings are silently lossy-decoded.

## `sources/perfetto/python/perfetto/common/repo_utils.py`
- Utility for locating the repository root by walking upward until `perfetto.rc` is found.
- Important symbols: `repo_root()` returns absolute root or `None`; `repo_dir(rel_path)` joins a relative path against that root, or against `''` if not found.
- Dependency is only `os`; comment notes compatibility with “amalgamated” scripts where `__file__` may live under different top-level layouts.
- Risks/study notes: if `perfetto.rc` is absent, `repo_dir` returns a relative path rather than failing, which can hide lookup errors.

## `sources/perfetto/python/perfetto/experimental/slice_breakdown/__init__.py`
- Package re-export for experimental slice breakdown helpers.
- Public surface is just `compute_breakdown` and `compute_breakdown_for_startup` imported from `breakdown.py`.
- Integration role: makes the experimental API available from the package root.
- Study note: no logic here; behavior lives entirely in the sibling module.

## `sources/perfetto/python/perfetto/experimental/slice_breakdown/breakdown.py`
- Provides higher-level trace analysis helpers that build SQL views/tables inside a `TraceProcessor` session and return pandas dataframes summarizing userspace slice self-time.
- `compute_breakdown(...)` derives bounds, creates helper view `modded_names`, flattens slices with `experimental_flat_slice`, joins thread state via `SPAN_JOIN`, optionally filters by `process.name` glob and `thread.is_main_thread`, then aggregates duration statistics and counts by process/thread/state/stack.
- `compute_breakdown_for_startup(...)` scopes the analysis to a single startup window by querying `android.startup.startups`; it raises `TraceProcessorException` when zero or multiple matching startups exist.
- Risks/study notes: SQL is built with f-strings, so filter values are interpolated directly; the function mutates TP session state (`DROP VIEW/TABLE`, `CREATE VIEW/VIRTUAL TABLE`); pandas is required because both helpers call `as_pandas_dataframe()`.

## `sources/perfetto/python/perfetto/prebuilts/manifests/heapprofd_glibc_preload.py`
- Generated manifest constant `HEAPPROFD_GLIBC_PRELOAD_MANIFEST` describing downloadable `libheapprofd_glibc_preload.so` prebuilts.
- Each entry includes `arch`, `file_name`, `file_size`, `url`, `sha256`, `platform`, and allowed `machine` values; visible targets are Linux `amd64`, `arm`, and `arm64`.
- Integration role: data source for generic prebuilt-fetch helpers such as `get_perfetto_prebuilt`.
- Study note: this is pinned release metadata (`v55.3`), so ABI selection is entirely manifest-driven.

## `sources/perfetto/python/perfetto/prebuilts/manifests/trace_processor_shell.py`
- Generated manifest `TRACE_PROCESSOR_SHELL_MANIFEST` for the `trace_processor_shell` executable across desktop and Android targets.
- Notable configuration: desktop entries carry `platform`/`machine` matching data, while Android entries rely on explicit `arch` selection and omit host-platform fields.
- Integration role: allows Python wrappers to resolve and fetch the correct `trace_processor_shell` binary, including the executable suffix on Windows.
- Risks/study notes: version pin is `v55.3`; manifest completeness is critical because missing or empty URLs are treated specially by the fetcher.

## `sources/perfetto/python/perfetto/prebuilts/manifests/tracebox.py`
- Generated manifest `TRACEBOX_MANIFEST` for the `tracebox` binary on macOS, Linux, and Android architectures.
- Structure mirrors other manifests: file name, size, URL, SHA-256, and host matching metadata where relevant.
- Integration role: consumed by the generic prebuilt download/runner utility.
- Study note: no Windows target is present in the visible manifest, so host resolution would fail there unless callers use `soft_fail` or another path.

## `sources/perfetto/python/perfetto/prebuilts/manifests/traceconv.py`
- Generated manifest `TRACECONV_MANIFEST` for the `traceconv` conversion tool across macOS, Linux, Android, and Windows.
- Important fields are the same pinned-download metadata used for cache validation and platform selection.
- Integration role: likely used by Python wrappers or scripts to fetch and execute the correct converter binary without building from source.
- Study note: this manifest includes both host-platform fields and Android-only explicit arch entries, matching the resolution logic in `perfetto_prebuilts.py`.

## `sources/perfetto/python/perfetto/prebuilts/perfetto_prebuilts.py`
- Implements the shared prebuilt acquisition path: select manifest entry for current platform/arch, download with `curl` into a cache, validate SHA-256, and execute or return the cached binary path.
- Key functions: `download_or_get_cached`, `get_perfetto_prebuilt(manifest, soft_fail=False, arch=None)`, and `run_perfetto_prebuilt(manifest)`. Cache location is `~/.local/share/perfetto/prebuilts`.
- Dependencies are standard library modules only (`hashlib`, `platform`, `subprocess`, etc.); platform matching uses `sys.platform.lower()` and `platform.machine().lower()`.
- Risks/study notes: checksum caching avoids recomputing file hashes but trusts the `.sha256` sidecar; download uses external `curl`; temporary filename randomness reduces, but does not fully coordinate, concurrent writers; on Unix `run_perfetto_prebuilt` replaces the current process via `os.execv`.

## `sources/perfetto/python/perfetto/protos/__init__.py`
- Marks `perfetto.protos` as a namespace package using `pkgutil.extend_path`.
- Integration role: allows proto modules to be spread across multiple distributions or source roots under the same package name.
- Dependencies are minimal: only `pkgutil`.
- Study note: there is intentionally no concrete API here; packaging behavior is the point.

## `sources/perfetto/python/perfetto/protos/perfetto/__init__.py`
- Namespace-package initializer for `perfetto.protos.perfetto`, again using `pkgutil.extend_path`.
- Integration role: supports distributed/generated proto modules sharing the `perfetto.protos.perfetto` package namespace.
- No runtime logic beyond package-path extension.
- Study note: necessary packaging glue for the generated protobuf modules above to coexist across install layouts.
