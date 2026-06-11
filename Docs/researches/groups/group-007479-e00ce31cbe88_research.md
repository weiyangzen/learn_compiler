## `sources/perfetto/protos/third_party/pprof/profile.proto`
Purpose: vendored pprof profile schema under `perfetto.third_party.perftools.profiles`, used to represent sampled stack/profile data without clashing with other pprof copies.

Important symbols/configuration: `Profile` is the root with `sample_type`, `sample`, `mapping`, `location`, `function`, and `string_table`; `Sample` links stacks via `location_id`; `Mapping` models loaded binaries; `Location` and `Line` encode symbolized/inlined frames; `Function` stores names/source info; `Label` adds per-sample metadata. Java options generate `com.google.perftools.profiles.ProfileProto`.

Dependencies/integration: self-contained proto3 schema, but many fields are indices into `string_table` and IDs into other repeated messages. The comments define strict relational invariants that downstream parsers/pretty-printers must honor.

Risks/study notes: correctness depends on ID/index consistency (`string_table[0] == ""`, nonzero IDs unique, `mapping_id`/`function_id`/`location_id` resolvable). `drop_frames`/`keep_frames` are regex string-table indices, not inline strings. Comments also specify gzip-compressed on-disk serialization, which is format-level behavior not enforced by proto syntax.

## `sources/perfetto/protos/third_party/primes/BUILD.gn`
Purpose: GN wrapper to compile the vendored Primes tracing proto.

Important symbols/configuration: imports `proto_library.gni`, defines `perfetto_proto_library("@TYPE@")` with source `primes_tracing.proto`, `import_dirs = [ "${perfetto_protobuf_src_dir}" ]`, and no explicit deps.

Dependencies/integration: build-time only; `@TYPE@` implies template-driven target naming from Perfetto’s proto build system. `import_dirs` exposes the shared protobuf include root.

Risks/study notes: minimal target, so any future cross-proto imports must be added explicitly. The unusual copyright year `2026` suggests this is newly added or mirrored content.

## `sources/perfetto/protos/third_party/primes/primes_tracing.proto`
Purpose: proto2 fork of a Primes/iOS tracing format for critical-path style traces inside Perfetto.

Important symbols/configuration: root `Trace` contains `id`, `name`, `start_time`, `duration`, repeated `TraceEdge`, and `root_call_site`. `TraceEdge` encodes `SliceBegin`, `SliceEnd`, or `Mark` via `oneof type`; `TraceEntityDetails` stores causal structure (`parent_id`, `follows_from_ids`, `flow_ids`) plus `CallSite`. Execution context metadata lives on `SliceBegin` (`thread_id`, `executor_*`, CPU times).

Dependencies/integration: self-contained schema under `perfetto.third_party.primes`; designed for consumers that reconstruct trace graphs by sorting edges by `(id, type)` and resolving only backward references.

Risks/study notes: comments define semantic ordering constraints not enforced by the wire format: referenced IDs must be numerically smaller, `thread_id`/`executor_id` zero is invalid, and executor semantics differ by `ExecutorType`. Reserved field numbers preserve compatibility with upstream Primes while intentionally dropping fields Perfetto does not use.

## `sources/perfetto/protos/third_party/simpleperf/BUILD.gn`
Purpose: GN build file for vendored simpleperf protos.

Important symbols/configuration: `perfetto_proto_library("@TYPE@")` generates both `"zero"` and `"cpp"` outputs for `cmd_report_sample.proto` and `record_file.proto`. It also emits a merged descriptor file named `simpleperf.descriptor` rooted at `cmd_report_sample.proto`.

Dependencies/integration: the descriptor artifact is important to Python-side trace/test tooling, especially code that dynamically instantiates simpleperf protos.

Risks/study notes: `descriptor_root_source` means import reachability matters; if new simpleperf protos are added but not reachable from `cmd_report_sample.proto`, they may not end up in the descriptor set consumers expect.

## `sources/perfetto/protos/third_party/simpleperf/cmd_report_sample.proto`
Purpose: proto2 schema for the `cmd_report_sample` file format emitted by simpleperf, including the framing rules in the header comment.

Important symbols/configuration: root `Record` uses `oneof record_data` over `Sample`, `LostSituation`, `File`, `Thread`, `MetaInfo`, and `ContextSwitch`. `Sample` carries `callchain`, event counters, and optional `UnwindingResult`. `File` holds symbol and mangled-symbol tables keyed by `id`. `option optimize_for = LITE_RUNTIME` keeps generated code smaller.

Dependencies/integration: package is `perfetto.third_party.simpleperf.proto`; this schema is used by test infrastructure to synthesize or decode simpleperf records and by descriptor-based dynamic proto creation.

Risks/study notes: the actual file format is not plain proto stream; it is magic/version + length-delimited `Record` messages terminated by size `0`. `symbol_id` can be `-1`, so consumers must not assume unsigned indexing. `event_type_id` depends on `MetaInfo.event_type` ordering.

## `sources/perfetto/protos/third_party/simpleperf/record_file.proto`
Purpose: proto3 schema for message types embedded in simpleperf `perf.data`-related features.

Important symbols/configuration: `DebugUnwindFeature` lists external files; `FileFeature` models DSOs with enum `DsoType`, symbol table, and `oneof type_specific_msg` for dex/elf/kernel-module details.

Dependencies/integration: complements `cmd_report_sample.proto`; Python tooling can dynamically decode these messages from descriptor sets when inspecting simpleperf-related binary data.

Risks/study notes: comments document intentional schema drift from upstream simpleperf, notably replacing a raw integer `type` with enum `DsoType` while relying on wire-format compatibility between enum/int32 and original uint32 storage.

## `sources/perfetto/protos/third_party/statsd/BUILD.gn`
Purpose: GN target for vendored statsd shell protos.

Important symbols/configuration: `perfetto_proto_library("config_@TYPE@")` generates only `"zero"` output for `shell_config.proto` and `shell_data.proto`.

Dependencies/integration: zero-copy/minimal generated code is enough here because these appear to be lightweight config/data payloads used by Perfetto statsd import paths.

Risks/study notes: target naming is prefixed `config_`, so downstream references need the right generated target name rather than the directory name.

## `sources/perfetto/protos/third_party/statsd/shell_config.proto`
Purpose: manual local copy of statsd shell subscription config types.

Important symbols/configuration: `StatsdShellSubscription` groups pushed `StatsdSimpleAtomMatcher` and pulled `StatsdPulledAtomSubscription`; pulled subscriptions add `freq_millis` and `packages`. Package is `perfetto.protos`.

Dependencies/integration: comments say this is a manual import of upstream statsd shell config and transitive dependencies, so wire compatibility with Android’s statsd shell schema is the key integration requirement.

Risks/study notes: because it is manually mirrored rather than imported, schema drift versus upstream is the main maintenance risk.

## `sources/perfetto/protos/third_party/statsd/shell_data.proto`
Purpose: manual local copy of the statsd shell data payload schema.

Important symbols/configuration: `ShellData` is very small: repeated raw `atom` bytes and matching `timestamp_nanos`. Package is `perfetto.proto` (singular), unlike `shell_config.proto`’s `perfetto.protos`.

Dependencies/integration: comments say it must exactly match `perfetto.protos.StatsdAtom` expectations.

Risks/study notes: the package-name mismatch with neighboring files is easy to overlook and may matter for descriptor lookups or generated bindings. Structural alignment between `atom` and `timestamp_nanos` is implied, not enforced.

## `sources/perfetto/python/BUILD`
Purpose: generated Bazel build file exporting the Python libraries/binaries for Perfetto’s Python tooling.

Important symbols/configuration: defines public libraries such as `trace_processor_py`, `batch_trace_processor`, `trace_uri_resolver`, `sql_processing`, and helper binaries like `trace_processor_py_example` and `experimental_slice_breakdown_bin`. Uses `PERFETTO_CONFIG` to wire repo-root artifacts and third-party deps (`pandas_py`, `protobuf_py`, resolver/vendor deps).

Dependencies/integration: Bazel mirror of GN targets; `trace_processor_py_no_resolvers` ships descriptor/data files and the trace processor shell binary as runtime data. Visibility is selectively public for reusable APIs.

Risks/study notes: this file is autogenerated by `tools/gen_bazel`, so manual edits are not durable. Bazel/GN skew is possible if target lists diverge between this file and `BUILD.gn`.

## `sources/perfetto/python/BUILD.gn`
Purpose: source-of-truth GN build definitions for the Python package/tooling subset shown here.

Important symbols/configuration: defines Python libraries for table generation, SQL processing, diff tests, trace processor APIs, URI resolvers, batch processing, and example binaries. `trace_processor_py_no_resolvers` bundles descriptor data and `..:trace_processor_shell`.

Dependencies/integration: feeds the generated Bazel `BUILD` and establishes the module graph used in-repo. Compared with Bazel, this file includes additional target `trace_processor_diff_tests`.

Risks/study notes: GN/Bazel parity needs attention; some target names differ (`trace_processor_stdlib_docs` vs `sql_processing`). Data dependencies are runtime-critical for descriptor-based APIs.

## `sources/perfetto/python/example.py`
Purpose: minimal CLI example showing how to instantiate `TraceProcessor`, run SQL, optionally use pandas, run a metric, and close cleanly.

Important symbols/configuration: parses `--address`, `--binary`, `--file`; constructs `TraceProcessorConfig(bin_path=args.binary)`; chooses among local trace, remote address, or both. Uses `QueryResultIterator` via `tp.query(...)`.

Dependencies/integration: depends on `perfetto.trace_processor` public API. Serves as documentation-by-example more than library logic.

Risks/study notes: error handling is intentionally coarse: missing address/file raises generic `Exception`, pandas conversion swallows all exceptions, and `am_metrics` is computed then unused. Good study entry point for API shape, not for production robustness.

## `sources/perfetto/python/generators/diff_tests/models.py`
Purpose: shared datamodels for diff-test discovery, configuration, execution results, and performance reporting.

Important symbols/configuration: `Config` centralizes runner inputs such as descriptor paths, extension descriptors, SQL overrides, and parallelism. `TestType` distinguishes query/metric/metric-v2/structured-query. `TestCase`, `PerfResult`, and `TestResult` wrap normalized test metadata and outcome parsing.

Dependencies/integration: imported by loader, runner, and executors. `TestCase.blueprint` ties back to the blueprint DSL in `testing.py`.

Risks/study notes: `PerfResult` and `TestResult` use assertions for file-format assumptions (`len(perf_lines)==1`, two comma-separated numbers), so malformed perf output aborts rather than degrading gracefully. Output normalization strips leading/trailing whitespace aggressively before comparison.

## `sources/perfetto/python/generators/diff_tests/runner.py`
Purpose: top-level diff test runner that discovers tests, determines enabled modules, generates traces, dispatches executors, and formats aggregate output.

Important symbols/configuration: `DiffTestsRunner.run()` builds metric descriptor defaults, uses `ProcessPoolExecutor`, and collects `TestResults`. `_run_test()` chooses `QueryTestExecutor`, `MetricTestExecutor`, `MetricV2TestExecutor`, or `StructuredQueryTestExecutor`. `_get_build_config()` probes `__intrinsic_modules` from the trace processor binary.

Dependencies/integration: coordinates `TestLoader`, `trace_generator.generate_trace_file`, executor classes, and `ProtoManager`. It is the control plane for the Python diff-test framework.

Risks/study notes: worker execution is process-based, so all objects passed into pool jobs must remain pickle-safe. `_get_build_config()` shells out to the target binary, making discovery sensitive to binary availability and runtime environment. Failure formatting mutates `result.passed = False` on mismatch/nonzero exit, even if the original result was otherwise marked differently.

## `sources/perfetto/python/generators/diff_tests/test_executor.py`
Purpose: execution backends for the four supported diff-test modes.

Important symbols/configuration: abstract `TestExecutor` wraps subprocess launch with `get_env(ROOT_DIR)`. `QueryTestExecutor`, `MetricTestExecutor`, `MetricV2TestExecutor`, and `StructuredQueryTestExecutor` construct trace processor command lines, parse stdout/stderr, and materialize `TestResult`. `_output_to_text_proto()` dynamically decodes hex-encoded binary proto output using descriptor files, including the vendored pprof descriptor.

Dependencies/integration: depends on protobuf text parsing, `ProtoManager`, blueprint types from `testing.py`, and the external `trace_processor` CLI semantics (`--run-metrics`, `query`, `--summary-spec`, etc.).

Risks/study notes: several broad `except:` blocks intentionally collapse decode/post-processing errors into placeholder strings, which helps test continuation but can hide root causes. Command assembly assumes specific CLI flags and output formats from `trace_processor`. Temporary spec/perf files are manually removed, so interrupted runs can leak files.

## `sources/perfetto/python/generators/diff_tests/test_loader.py`
Purpose: discovers diff tests via `include_index`, filters by name/module availability, resolves file paths, and converts blueprints into concrete `TestCase` objects.

Important symbols/configuration: `discover_and_load_tests()` is the main entrypoint; `_validate_test()` enforces module dependencies; `_get_*` helpers map `Path` vs `DataPath` and load expected outputs from disk or inline blueprint content.

Dependencies/integration: dynamic import of `include_index.fetch_all_diff_tests`, heavy use of blueprint type predicates from `testing.py`, returns `DiscoveredTests` from `models.py`.

Risks/study notes: it mutates `sys.path` temporarily for discovery, which is simple but global. Missing files raise `AssertionError`, so repository layout issues fail hard. Structured query support adds separate spec file/textproto resolution paths.

## `sources/perfetto/python/generators/diff_tests/testing.py`
Purpose: the DSL layer for authoring diff tests and representing trace/query/output variants.

Important symbols/configuration: lightweight dataclasses such as `Path`, `DataPath`, `Metric`, `MetricV2SpecTextproto`, `StructuredQuery`, `Json`, `Csv`, `TextProto`, `BinaryProto`, `SimpleperfProto`, `Systrace`. `DiffTestBlueprint` bundles a trace, query, expected output, optional `TraceInjector`, register-files directory, and module dependencies. `TestSuite.fetch()` reflects over `test_*` methods to collect blueprints.

Dependencies/integration: foundational module for loader/executors/generator. `PrintProfileProto()` is a custom post-processor for pprof binary-proto comparisons.

Risks/study notes: `StructuredQuery` relies on a “one of spec_file/spec_textproto” convention documented in comments but not enforced by a validator here. `TraceInjector.inject()` mutates matching trace packets by field name, so it depends on descriptor/runtime field presence and can silently mis-target if packet schema changes.

## `sources/perfetto/python/generators/diff_tests/trace_generator.py`
Purpose: synthesizes concrete trace files for tests from textproto, Python generators, inline raw text, or synthetic simpleperf records, and can rewrite traces with `TraceInjector`.

Important symbols/configuration: `TraceGenerator` methods serialize Perfetto textproto traces, execute Python trace generators, and encode the simpleperf framing format (`SIMPLEPERF` magic, version, length-delimited `Record`s). `generate_trace_file()` chooses the strategy based on `DiffTestBlueprint`. `modify_trace()` reparses a protobuf trace, mutates packets, and reserializes.

Dependencies/integration: uses `ProtoManager`, `google.protobuf.text_format`, and blueprint types from `testing.py`. The simpleperf path intentionally switches to a dedicated descriptor instead of general Perfetto extensions.

Risks/study notes: non-protobuf raw traces are just written as text, so later `modify_trace()` can fail if applied to non-protobuf inputs. `serialize_python_trace()` broadens `PYTHONPATH` and spawns a separate process group to isolate Ctrl+C behavior. Temporary files are created with `delete=False` for Windows compatibility.

## `sources/perfetto/python/generators/diff_tests/utils.py`
Purpose: shared utilities for descriptor loading, terminal colors, environment setup, Ctrl+C handling, trace descriptor resolution, and text diffs.

Important symbols/configuration: `ProtoManager` loads `FileDescriptorSet`s and builds dynamic message classes via `message_factory.GetMessages`. `ColorFormatter` conditionally emits ANSI colors. `get_env()` injects `PERFETTO_BINARY_PATH` and platform-specific toolchain directories. `setup_ctrl_c_handler()` installs a group-aware SIGINT handler.

Dependencies/integration: used across runner, executors, and trace generation. `get_trace_descriptor_path()` encodes the expected generated-descriptor layout, including `gcc_like_host` fallback.

Risks/study notes: `read_all_tests()` appears to call `discover_and_load_tests(name_filter)` with a missing `enabled_modules` argument relative to the visible loader signature, suggesting skew or dead code in this subset. Ctrl+C handling uses `os._exit`, favoring fast shutdown over cleanup hooks.

## `sources/perfetto/python/generators/sql_processing/docs_extractor.py`
Purpose: extracts doc-comment blocks attached to SQL objects from raw stdlib SQL text.

Important symbols/configuration: `DocsExtractor.extract()` runs `_extract_for_kind()` over tables/views, functions, table functions, macros, and includes. Each result is an `Extract` with `obj_kind`, regex match groups, and accumulated comment text.

Dependencies/integration: relies on regex helpers from `sql_processing.utils` (`PATTERN_BY_KIND`, `match_pattern`, `extract_comment`) and feeds `docs_parse.py`.

Risks/study notes: extraction is purely comment-adjacent and syntax-regex driven; it does not validate semantic SQL structure. `_extract_from_comment()` keeps stripped comment text with newline separators but currently ignores the local `stripped` variable, so formatting cleanup is minimal.

## `sources/perfetto/python/generators/sql_processing/docs_parse.py`
Purpose: parses extracted SQL docs into structured module/function/table metadata and enforces naming/documentation conventions.

Important symbols/configuration: `DocParseOptions`, `Arg`, parser classes (`TableViewDocParser`, `FunctionDocParser`, `TableFunctionDocParser`, `MacroDocParser`, `IncludeParser`), and output models (`ParsedModule`, `ModuleDoc`, `TableOrView`, `Function`, `TableFunction`, `Macro`, `Include`). `parse_file()` orchestrates module-doc extraction, object parsing, and error aggregation.

Dependencies/integration: depends on `DocsExtractor` plus many regex/constants from `sql_processing.utils`. Output is consumed by `stdlib_parser.py` and likely doc/lint generators.

Risks/study notes: validation is convention-heavy: module prefixes, snake_case, allowed SQL object types, per-column/arg documentation, return docs, and variadic argument ordering. Many checks are string/regex based, so malformed-but-close SQL can yield noisy parser errors rather than resilient recovery.

## `sources/perfetto/python/generators/sql_processing/stdlib_parser.py`
Purpose: higher-level library for scanning the Perfetto SQL stdlib and formatting parsed results for multiple consumers.

Important symbols/configuration: `find_stdlib_path()`, `get_module_name()`, `parse_all_modules()`, plus formatter functions `format_entities()`, `format_docs()`, and `format_full()`. It enriches parsed docs with curated tags and data-check SQL via `stdlib_tags` and `trace_data_checks`.

Dependencies/integration: sits above `docs_parse.parse_file()`. `format_docs()` shapes JSON-like structures for doc generation; `format_entities()` supports dependency/entity checks; `format_full()` exposes raw SQL plus summary counts.

Risks/study notes: filtering is regex-based on relative paths, and invalid regexes become `ValueError`. `format_docs()` embeds policy choices like summary sentence extraction and table/column reference parsing from `long_type`. It imports `python.perfetto.trace_data_checks`, which is not shown here, so data-check semantics are external.

## `sources/perfetto/python/generators/sql_processing/stdlib_tags.py`
Purpose: curated metadata tables for stdlib module discovery and documentation ranking.

Important symbols/configuration: `VALID_TAGS`, large `MODULE_TAGS` mapping, `_validate_tags()` import-time validator, `TABLE_IMPORTANCE`, and lookup helpers `get_tags()`, `get_all_unique_tags()`, `get_table_importance()`.

Dependencies/integration: used by `stdlib_parser.format_docs()` to annotate modules/tables. Import-time validation fails fast if tag curation is inconsistent.

Risks/study notes: this is manually maintained policy data, so staleness is the primary risk. Because `_validate_tags()` runs at import time, a single invalid entry breaks all tooling that imports the module.

## `sources/perfetto/python/generators/sql_processing/utils.py`
Purpose: regex definitions and validation helpers for parsing and linting Perfetto SQL stdlib modules.

Important symbols/configuration: object-type regex patterns (`CREATE_*`, `INCLUDE_PATTERN`, `ARG_DEFINITION_PATTERN`), `ObjKind`, allowlists/prefix policies (`ALLOWED_PREFIXES`, `OBJECT_NAME_ALLOWLIST`, `CREATE_TABLE_ALLOWLIST`), type allowlists, and checks like `check_banned_words`, `check_banned_create_table_as`, `check_banned_patterns`.

Dependencies/integration: core utility module used by both doc extraction/parsing and SQL linting.

Risks/study notes: parsing is regex-backed rather than grammar-backed, which keeps tooling lightweight but can mis-handle edge-case SQL formatting. `match_pattern()` stores match groups rather than the match object itself, so downstream code must know positional group layouts exactly.

## `sources/perfetto/python/generators/trace_processor_table/public.py`
Purpose: public Python API for declaring C++ trace-processor tables and columns before code generation.

Important symbols/configuration: declarative dataclasses/enums: `ColumnFlag`, `SqlAccess`, `CppAccess`, `CppAccessDuration`, `Column`, `ColumnDoc`, `TableDoc`, `WrappingSqlView`, `Table`, and concrete `CppColumnType` subclasses (`CppInt64`, `CppString`, `CppOptional`, `CppTableId`, `Alias`, etc.).

Dependencies/integration: upstream input model for `trace_processor_table.util` and `serialize.py`, which convert these declarations into generated C++ headers.

Risks/study notes: many performance/ABI-relevant semantics are encoded here as flags/access modes, not inferred later. `Alias` columns are metadata-only re-exports and need special handling in generators. `use_legacy_table_backend` is a migration escape hatch that generators still honor.

## `sources/perfetto/python/generators/trace_processor_table/serialize.py`
Purpose: emits C++ table class code from parsed table definitions.

Important symbols/configuration: `ColumnSerializer` computes per-column C++ types, dataframe storage/nullability/sort tags, cursor and row accessors, and insert expressions. `TableSerializer` assembles full class definitions plus static specs. `serialize_header()` and `serialize_fwd_header()` build include files.

Dependencies/integration: consumes `ParsedTable`/`ParsedColumn` and type parsing from `util.py`; targets Perfetto’s dataframe backend (`dataframe::CreateTypedDataframeSpec`, `TypedCursor`, etc.).

Risks/study notes: generation logic embeds many subtle storage-policy decisions, especially nullability selection and legacy no-transform ID behavior. Output correctness depends on `parse_type()` and column flags staying in sync with C++ runtime expectations. There are several performance-motivated branches for strings/IDs/optional columns that are easy to regress.

## `sources/perfetto/python/generators/trace_processor_table/util.py`
Purpose: parses declarative table definitions into normalized forms for serialization and dependency ordering.

Important symbols/configuration: `ParsedType`, `ParsedColumn`, `ParsedTable`, `parse_type[_with_cols]()`, `typed_column_type()`, `data_layer_type()`, `find_table_deps()`, `public_sql_name()`, `_create_implicit_columns_for_root()`, `_topological_sort_table_and_deps()`, and `parse_tables_from_modules()`.

Dependencies/integration: bridges `public.py` declarations and `serialize.py` codegen. It imports modules dynamically and expects each to export `ALL_TABLES`.

Risks/study notes: type parsing bakes in special legacy treatment for `ThreadTable` and `ProcessTable` IDs as raw `uint32_t`. Topological sorting includes dependency tables not explicitly requested, then filters output back down, which is convenient but means hidden dependency issues can surface during parse time.

## `sources/perfetto/python/perfetto/__init__.py`
Purpose: lightweight namespace-package initializer for in-repo `perfetto` imports.

Important symbols/configuration: `pkgutil.extend_path` extends `__path__`.

Dependencies/integration: allows the package to span multiple roots/install locations.

Risks/study notes: intentionally minimal; behavior depends on Python namespace/package resolution rather than explicit imports.

## `sources/perfetto/python/perfetto/batch_trace_processor/__init__.py`
Purpose: re-export surface for the batch trace processor package.

Important symbols/configuration: imports and exposes `TraceListReference`, `BatchTraceProcessorConfig`, and `BatchTraceProcessor`.

Dependencies/integration: thin convenience layer over `api.py`.

Risks/study notes: no logic; API stability depends entirely on the imported symbols.

## `sources/perfetto/python/perfetto/batch_trace_processor/api.py`
Purpose: high-level API for running queries/metrics/functions across many traces in parallel.

Important symbols/configuration: `FailureHandling`, `BatchTraceProcessorConfig`, `Stats`, and `BatchTraceProcessor`. Core methods are `metric`, `query`, `query_and_flatten`, `query_polars`, `query_and_flatten_polars`, `query_single_result`, `execute`, and `close`. Uses `ResolverRegistry` to resolve trace references and separate executors for load vs query phases.

Dependencies/integration: layered over `perfetto.trace_processor.api.TraceProcessor`, URI resolvers, pandas, and optional polars. Platform-specific executor customization comes from `PlatformDelegate`.

Risks/study notes: error handling only special-cases `TraceProcessorException` during execution, returning empty pandas frames under `INCREMENT_STAT`; arbitrary exceptions during execution are not normalized here. Resource management is manual but supports context-manager use. Load parallelism is capped at `MAX_LOAD_WORKERS = 32`, query parallelism defaults to CPU count.

## `sources/perfetto/python/perfetto/batch_trace_processor/platform.py`
Purpose: platform extension hook for customizing thread-pool executors used by `BatchTraceProcessor`.

Important symbols/configuration: `PlatformDelegate.create_query_executor()` and `create_load_executor()` both default to `None`.

Dependencies/integration: imported and instantiated in `batch_trace_processor.api`; external/internal builds can replace `PLATFORM_DELEGATE` with a subclass.

Risks/study notes: default behavior is intentionally no-op; custom delegates must preserve executor semantics expected by the batch API.

## `sources/perfetto/python/perfetto/bigtrace/api.py`
Purpose: client wrapper for querying a remote Bigtrace orchestrator over gRPC and flattening results into pandas.

Important symbols/configuration: `Bigtrace` sets max gRPC message sizes, builds `BigtraceOrchestratorStub`, and exposes `query(traces, sql_query)`. Each streamed `BigtraceQueryResponse` is converted via `QueryResultIterator`, and a `_trace_address` column is inserted.

Dependencies/integration: depends on generated orchestrator proto/grpc modules, pandas, `grpc`, and shared `PerfettoException`.

Risks/study notes: assumes each response has at least one `result` entry (`results[0].column_names`), so empty per-trace result streams would fail. Errors are wrapped only for `grpc.RpcError`; local data-shape issues propagate directly.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/bigtrace/orchestrator_pb2.py`
Purpose: generated protobuf runtime for the Bigtrace orchestrator schema.

Important symbols/configuration: validates protobuf runtime version `5.29.0`, registers serialized descriptors, and defines `BigtraceQueryArgs`, `BigtraceQueryResponse`, and `BigtraceOrchestrator` service descriptor metadata. Imports `trace_processor_pb2.QueryResult`.

Dependencies/integration: used by `bigtrace/api.py` and grpc stub code. Message fields show `traces`, optional `sql_query`, optional `trace`, and repeated `result`.

Risks/study notes: generated file is not hand-maintained; runtime-version checks can fail if the installed protobuf package is too old/new relative to generated code.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/bigtrace/orchestrator_pb2.pyi`
Purpose: type stub for the generated Bigtrace orchestrator protobuf module.

Important symbols/configuration: exposes typed definitions for `BigtraceQueryArgs` and `BigtraceQueryResponse`, including repeated container element types.

Dependencies/integration: improves static typing/IDE support for code importing generated protos.

Risks/study notes: must stay aligned with the generated `.py`; stale stubs can mislead type checkers even if runtime behavior still works.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/bigtrace/orchestrator_pb2_grpc.py`
Purpose: generated gRPC client/server scaffolding for the Bigtrace orchestrator service.

Important symbols/configuration: version gate against `grpcio>=1.71.0`; defines `BigtraceOrchestratorStub`, `BigtraceOrchestratorServicer`, `add_*_to_server`, and experimental convenience class `BigtraceOrchestrator`. RPC shape is unary-stream `Query`.

Dependencies/integration: used directly by `bigtrace/api.py` for client calls.

Risks/study notes: strict runtime version enforcement can break environments with mismatched grpc packages. Generated server skeleton returns `UNIMPLEMENTED` until filled in elsewhere.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/common/descriptor_pb2.py`
Purpose: generated protobuf runtime for Perfetto’s vendored descriptor schema.

Important symbols/configuration: defines messages analogous to descriptor.proto (`FileDescriptorSet`, `FileDescriptorProto`, `DescriptorProto`, `FieldDescriptorProto`, etc.) under `perfetto.protos`, with runtime-version validation.

Dependencies/integration: likely supports environments where Perfetto wants descriptor protos in its own namespace rather than `google.protobuf.descriptor_pb2`.

Risks/study notes: large generated surface with many enums/messages; any consumer expecting exact google descriptor types must account for namespace differences.

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/common/descriptor_pb2.pyi`
Purpose: type stub for the generated vendored descriptor proto module.

Important symbols/configuration: provides typed message and enum declarations for the full descriptor schema, including nested messages and repeated container types.

Dependencies/integration: static typing companion to `descriptor_pb2.py`.

Risks/study notes: same alignment risk as other `.pyi` files; correctness matters because the schema surface is broad and nested.
