## `sources/perfetto/python/perfetto/trace_builder/proto_builder.py`
Purpose: tiny Python-side trace construction helpers for Perfetto protobuf traces, with both in-memory and streaming modes.

Important symbols/configuration: `TraceProtoBuilder` owns a `Trace` proto and exposes `add_packet()` plus `serialize()`. `StreamingTraceProtoBuilder` takes `IO[bytes]`, creates standalone `TracePacket`s via `create_packet()`, then wraps each packet in a fresh `Trace` inside `write_packet()`.

Dependencies/integration: depends directly on generated `perfetto_trace_pb2.Trace` and `TracePacket`; this is a producer-side utility for tests, examples, or synthetic trace generation.

Risks/study notes: streaming output serializes one `Trace` message per packet, so readers must accept concatenated protobuf messages rather than one monolithic proto object. No flushing, validation, or type checks on the file-like sink.

## `sources/perfetto/python/perfetto/trace_data_checks.py`
Purpose: auto-generated registry of SQL presence checks for important Perfetto stdlib modules/tables.

Important symbols/configuration: `check_to_query(check)` wraps a probe into `SELECT EXISTS(... LIMIT 1) AS has_data`. `MODULE_DATA_CHECK_SQL` maps module names to coarse presence queries; `TABLE_DATA_CHECK_SQL` provides finer per-table probes for modules where one module-level check is too broad.

Dependencies/integration: pure data module; intended for trace-processor/stdlib tooling that wants to quickly detect whether trace data needed by a module exists.

Risks/study notes: queries are string literals with hard-coded table/view names, so schema drift or renamed intrinsic views will silently stale this file until regeneration. Because it is generated, local edits are expected to be overwritten.

## `sources/perfetto/python/perfetto/trace_processor/__init__.py`
Purpose: package re-export surface for the trace processor Python API.

Important symbols/configuration: re-exports `TraceProcessor`, `TraceProcessorConfig`, `TraceProcessorException`, `TraceProcessorHttp`, and `TraceReference`.

Dependencies/integration: thin facade over `perfetto.trace_processor.api` and `http`, giving callers a short import path.

Risks/study notes: no local logic; API surface stability is controlled entirely by imported modules.

## `sources/perfetto/python/perfetto/trace_processor/api.py`
Purpose: main high-level Python binding for launching/connecting to `trace_processor`, loading a single trace, querying SQL, and decoding metric/summary protos.

Important symbols/configuration: `SqlPackage` models extra SQL package injection; `TraceProcessorConfig` carries binary path, port policy, verbosity, raw ftrace ingestion, dev features, resolver registry, startup timeout, extra flags, and SQL packages. `TraceProcessor` wires `PLATFORM_DELEGATE`, `ProtoFactory`, resolver-based trace loading, `query`, `metric`, `trace_summary`, metatrace controls, context-manager support, and subprocess cleanup.

Dependencies/integration: depends on `TraceProcessorHttp` for RPC, `load_shell` to spawn the backend, `ResolverRegistry` to normalize file/generator/URI inputs, and `ProtoFactory` to decode binary responses. It is the public integration point most tests and tools consume.

Risks/study notes: `config: TraceProcessorConfig = TraceProcessorConfig()` is a shared default instance pattern. `close()` assumes `self.http.conn` exists if `http` exists; subprocess lifecycle and destructor cleanup are best-effort and can be fragile during interpreter shutdown.

## `sources/perfetto/python/perfetto/trace_processor/http.py`
Purpose: low-level HTTP RPC client for the trace processor shell.

Important symbols/configuration: `TraceProcessorHttp` opens one `http.client.HTTPConnection` and exposes RPC-shaped methods: `execute_query`, `compute_metric`, `trace_summary`, `parse`, `notify_eof`, `status`, and metatrace helpers.

Dependencies/integration: builds request/response protos via `ProtoFactory`; used exclusively by higher-level `TraceProcessor`.

Risks/study notes: no retries, no explicit timeout management, and no status-code checks beyond attempting to parse the response body as a proto. Connection reuse is stateful, so bad server behavior can poison subsequent calls.

## `sources/perfetto/python/perfetto/trace_processor/platform.py`
Purpose: platform abstraction layer for resource lookup, binary download/caching, free-port selection, and default resolver registration.

Important symbols/configuration: `SHELL_URL` points to `https://get.perfetto.dev/trace_processor`. `get_shell_path()` optionally validates `bin_path`, otherwise caches the downloaded shell in tempdir and refreshes it if empty or older than 7 days. `get_bind_addr()` optionally allocates an ephemeral port. `default_resolver_registry()` seeds `PathUriResolver`.

Dependencies/integration: used by `TraceProcessor` and `load_shell` to decouple environment-specific behavior.

Risks/study notes: tempdir caching means concurrent writers or partial downloads can matter. The “find free port then close socket” pattern has a race before the subprocess binds.

## `sources/perfetto/python/perfetto/trace_processor/protos.py`
Purpose: dynamic protobuf class factory for all RPC and metric/summary message types used by the Python bindings.

Important symbols/configuration: `ProtoFactory` loads `trace_processor.descriptor` and `metrics.descriptor` into a `DescriptorPool`, then materializes message classes with `message_factory.GetMessageClass` or legacy `GetPrototype`.

Dependencies/integration: depends on `PlatformDelegate.get_resource()` for descriptor bytes and on `google.protobuf` runtime APIs. All RPC client code uses these generated-at-runtime message classes instead of checked-in Python stubs.

Risks/study notes: correctness depends on the packaged `.descriptor` files matching the backend binary. There is an explicit compatibility branch for old protobuf runtimes in AOSP.

## `sources/perfetto/python/perfetto/trace_processor/shell.py`
Purpose: subprocess launcher for `trace_processor_shell` in HTTP daemon mode.

Important symbols/configuration: `TP_PORT = 9001` is the fixed port when `unique_port=False`. `load_shell()` computes bind address, resolves executable path, handles Windows `.exe` vs Python-script launch, appends flags like `--no-ftrace-raw`, `--dev`, `--add-sql-package`, and polls `/status` until startup succeeds or times out.

Dependencies/integration: depends on `PlatformDelegate`, `PerfettoException`, `urllib.request` for readiness probing, and `SqlPackage` typing via `TYPE_CHECKING`. Called by `TraceProcessor._create_tp_http`.

Risks/study notes: readiness loop sleeps in one-second increments and treats startup as failed quickly by default. Stderr is discarded when `verbose=True`, so failure diagnostics differ by mode.

## `sources/perfetto/python/perfetto/trace_uri_resolver/__init__.py`
Purpose: package marker only.

Important symbols/configuration: none.

Dependencies/integration: makes `trace_uri_resolver` importable as a package.

Risks/study notes: empty file; all functionality lives in sibling modules.

## `sources/perfetto/python/perfetto/trace_uri_resolver/path.py`
Purpose: built-in resolver that treats a URI/path argument as a local file-backed trace.

Important symbols/configuration: `PathUriResolver` subclasses `TraceUriResolver`, leaves `PREFIX = None`, stores `path`, and returns one `Result` with `util.file_generator(self.path)` plus metadata `{'_path': self.path}`. `from_trace_uri()` ignores structured parsing and passes the raw arg string as a path.

Dependencies/integration: registered by default in `PlatformDelegate.default_resolver_registry()`. Supplies `_path` metadata used by tests and batch APIs.

Risks/study notes: `PREFIX=None` is deliberate because plain filesystem paths are detected outside prefix-based URI dispatch. No path validation occurs until the generator opens the file.

## `sources/perfetto/python/perfetto/trace_uri_resolver/registry.py`
Purpose: normalizes heterogeneous trace references into generator/metadata pairs and recursively resolves nested resolvers/URIs.

Important symbols/configuration: `TraceReference`/`TraceListReference` unions define accepted inputs. `ResolverRegistry` holds `PREFIX -> resolver class`, `register()`, `resolve()`, and `_resolve_ref()`. `_merge_metadata()` merges outer then inner metadata, allowing inner keys to override.

Dependencies/integration: depends on `util.parse_trace_uri`, `util.read_generator`, resolver base types, and is central to `TraceProcessor` input handling.

Risks/study notes: `_resolver_from_uri()` directly indexes `self.registry[resolver_name]`, so unknown prefixes become `KeyError`. Constructor uses `resolvers: List[...] = []`, another shared mutable default pattern.

## `sources/perfetto/python/perfetto/trace_uri_resolver/resolver.py`
Purpose: base abstraction and URI parsing machinery for pluggable trace resolvers.

Important symbols/configuration: defines `TraceUri`, `TraceGenerator`, `TraceContent`, generic `ConstraintClass` with operators, `Constraint` helper aliases, and `TraceUriResolver` with nested `Result`. `from_trace_uri()` introspects `__init__` type hints and `_args_dict_from_uri()` to map URI syntax into constructor kwargs.

Dependencies/integration: depends on `util.parse_trace_uri`; concrete resolvers subclass this and are registered in `ResolverRegistry`.

Risks/study notes: `TraceUriResolver.Result.__init__(metadata: Dict[str, str] = dict())` uses a mutable default. URI parsing supports operator constraints only when the constructor type hints expose `ConstraintClass` in their union.

## `sources/perfetto/python/perfetto/trace_uri_resolver/util.py`
Purpose: shared utilities for resolver input normalization, trace streaming, and simple constraint-list formatting.

Important symbols/configuration: `MAX_BYTES_LOADED = 1 * 1024 * 1024` caps chunk size for `read_generator()`. `parse_trace_uri()` distinguishes paths from `prefix:args` URIs, including Windows-drive special-casing. `to_bool`, `to_list`, `_cs_list`, `and_list`, and `or_list` support resolver implementations.

Dependencies/integration: used by resolvers, registry, and path resolver.

Risks/study notes: `parse_trace_uri()` will reject single-character prefixes on non-Windows, which prevents ambiguity but may surprise custom resolver authors. `merge_dicts` is shallow.

## `sources/perfetto/python/run_tests.py`
Purpose: repository-local Python test runner that wires env vars to built binaries and assembles a `unittest` suite.

Important symbols/configuration: requires `numpy` and `pandas`; expects positional `host_out_path`; sets `SHELL_PATH`, `ORCHESTRATOR_PATH`, `WORKER_PATH`, and `ROOT_DIR`. It conditionally includes `bigtrace_api_integrationtest` only if `WORKER_PATH` exists.

Dependencies/integration: imports the test modules directly and is tightly coupled to a built host output tree.

Risks/study notes: test discovery is manual, so new modules must be added here. The dependency gate only checks `numpy`/`pandas`, not optional `polars`.

## `sources/perfetto/python/setup.py`
Purpose: packaging metadata for the `perfetto` PyPI package.

Important symbols/configuration: `_version_from_changelog()` scans the top released `vX.Y` entry in `../CHANGELOG` and maps it to package version `0.X.Y`. `setup()` declares package list, ships `*.descriptor` under `perfetto.trace_processor`, and makes `protobuf` mandatory with optional `numpy`/`pandas`/`polars` extras.

Dependencies/integration: uses `distutils.core.setup`, local changelog parsing, and assumes checked-in package layout matches the declared package names.

Risks/study notes: `distutils` is legacy. `download_url` is hard-coded to a commit zip and can drift from the derived version.

## `sources/perfetto/python/test/__init__.py`
Purpose: package marker for tests.

Important symbols/configuration: none.

Dependencies/integration: allows `from test import ...` in `run_tests.py`.

Risks/study notes: empty file.

## `sources/perfetto/python/test/api_integrationtest.py`
Purpose: end-to-end tests for `TraceProcessor`, resolver metadata behavior, trace loading modes, SQL package injection, trace summary APIs, and some batch-trace flows.

Important symbols/configuration: defines test resolvers `SimpleResolver` and `RecursiveResolver`, observer `SimpleObserver`, helper constructors `create_batch_tp`, `create_tp`, and many `TestApi` cases covering invalid traces, subprocess startup failure, path/file/generator loading, metadata merging, `extra_flags`, `add_sql_packages`, and `trace_summary` textproto/binary modes.

Dependencies/integration: depends on built binaries via env vars from `run_tests.py`, real test trace files, `BatchTraceProcessor`, pandas frame equality, and `ProtoFactory`.

Risks/study notes: comments about “metadata should be empty” conflict with assertions that direct path loads include `{'_path': ...}`. Coverage is strong for the public API surface but assumes backend shell behavior and sample trace fixtures.

## `sources/perfetto/python/test/bigtrace_api_integrationtest.py`
Purpose: integration tests for distributed Bigtrace querying against local worker/orchestrator processes.

Important symbols/configuration: `setUpClass` spawns three workers plus one orchestrator, then creates a `perfetto.bigtrace.api.Bigtrace` client. Tests validate simple counts, `INCLUDE PERFETTO MODULE`, and error handling for empty/invalid trace address formats and unauthenticated GCS.

Dependencies/integration: depends on `WORKER_PATH`, `ORCHESTRATOR_PATH`, sample trace files, and an external `perfetto.bigtrace.api` package not shown here.

Risks/study notes: heavy integration fixture with fixed localhost ports; failures can come from process startup timing, networking, or external binaries rather than Python logic alone.

## `sources/perfetto/python/test/bigtrace_gcs_manualtest.py`
Purpose: manual test scaffold for Bigtrace against a real GCS bucket and GKE deployment.

Important symbols/configuration: hard-coded placeholders `TRACE_BUCKET_NAME`, `TRACE_PATH`, `ORCHESTRATOR_ADDRESS`, and `QUERY_RESULT_COUNT`. Tests only cover valid/invalid GCS paths.

Dependencies/integration: requires external infrastructure; not suitable for hermetic CI as written.

Risks/study notes: `setUpClass` is defined without `@classmethod`, unlike the other manual/integration test. Constants must be edited before use.

## `sources/perfetto/python/test/query_result_iterator_unittest.py`
Purpose: unit tests for `QueryResultIterator` row iteration plus pandas/polars conversions.

Important symbols/configuration: constructs synthetic `CellsBatch` protos from `ProtoFactory`, aliases cell enum values, and validates single-batch, multi-batch, null handling, malformed batches, invalid cell types, and missing-polars behavior.

Dependencies/integration: depends on `perfetto.common.query_result_iterator`, dynamic protos, and optional `polars`.

Risks/study notes: one pandas test (`test_empty_batch_as_pandas`) references undefined `str_values`/`int_values`, which is a local test bug visible in the snippet. The suite exercises data-integrity assumptions encoded in the iterator.

## `sources/perfetto/python/test/resolver_unittest.py`
Purpose: unit tests for URI parsing, resolver recursion, metadata propagation, and constraint parsing.

Important symbols/configuration: defines `SimpleResolver` and `RecursiveResolver`, then validates `ResolverRegistry.resolve`, `parse_trace_uri`, `to_list`, `_cs_list`, `and_list`, `or_list`, and `_args_dict_from_uri` across equality and constraint operators.

Dependencies/integration: covers the resolver subsystem in isolation, with no trace processor backend.

Risks/study notes: tests confirm inner metadata overrides outer metadata for shared keys, matching `_merge_metadata()` semantics.

## `sources/perfetto/python/test/stdlib_unittest.py`
Purpose: parser-level tests for Perfetto SQL stdlib documentation and naming conventions.

Important symbols/configuration: imports `Arg` and `parse_file` from `python.generators.sql_processing.docs_parse`; validates prefix rules, multiline comments, schema docs, function/macro docs, and bans on `CREATE OR REPLACE`.

Dependencies/integration: this is a consumer of the SQL docs parser rather than the trace processor runtime.

Risks/study notes: strong rule-focused coverage; failures here indicate stdlib documentation contract changes, not runtime regressions.

## `sources/perfetto/python/tools/batch_trace_processor_shell.py`
Purpose: interactive/batch CLI around `BatchTraceProcessor` for tabular queries and simple histogram/count exploration.

Important symbols/configuration: `TpBatchShell` implements `cmd.Cmd` commands `table`, `histogram`, `vhistogram`, `count`, `close`, `quit`, and `EOF`. `main()` accepts file lists, query file execution, and interactive fallback.

Dependencies/integration: depends on `BatchTraceProcessor`, pandas/numpy, `plotille`, and `TraceProcessorConfig`.

Risks/study notes: `print_percentiles` assumes returned values can be indexed back into `self.files`; duplicate values may pick the first matching file rather than a unique exemplar. Minimal input validation.

## `sources/perfetto/python/tools/check_imports.py`
Purpose: static dependency policy checker for the TypeScript UI source tree.

Important symbols/configuration: `DEPS_ALLOWLIST` encodes allowed import graph edges; helper functions enumerate `.ts` files, normalize paths, infer plugin-declared dependencies from `static readonly dependencies`, parse imports, and emit graph or DOT output. `check_one_import()` enforces same-directory/subdirectory allowance, allowlist rules, node_modules wildcarding, and plugin dependency declarations.

Dependencies/integration: operates on `ui/src`, the filesystem, and regex-parsed import syntax. Used as a presubmit-style architectural boundary check.

Risks/study notes: import parsing is regex-based and only matches `import ... from '...'`; dynamic imports or unusual formatting are outside visible handling. Plugin dependency extraction can raise on ambiguous or unresolved declarations.

## `sources/perfetto/python/tools/check_ratchet.py`
Purpose: ratchet-style presubmit that prevents regressions in counts of discouraged patterns in UI TypeScript sources.

Important symbols/configuration: `Check` dataclass plus `CHECKS` for eslint `no-explicit-any` suppressions and `RUN_METRIC(` uses. `do_check()` scans all `.ts` files and fails if counts increase or, intentionally, if counts decrease until the expected constants are updated.

Dependencies/integration: tied to `ui/src` and intended for CI/presubmit use.

Risks/study notes: counts are regex-based and can be fooled by comments/strings. The script intentionally returns failure on improvement to force manual ratchet updates.

## `sources/perfetto/python/tools/code_format_all.py`
Purpose: top-level formatter aggregator.

Important symbols/configuration: assembles `ClangFormat`, `GnFormat`, `Yapf`, `SyntaqliteFmt`, `RustFormat`, and `UI_CODE_FORMATTERS`, then delegates to `run_code_formatters`.

Dependencies/integration: thin orchestrator across sibling formatter modules.

Risks/study notes: behavior is inherited from `code_format_utils`; this file itself contains no filtering logic.

## `sources/perfetto/python/tools/code_format_clang.py`
Purpose: formatter wrapper for C/C++/Proto sources using bundled `clang-format`.

Important symbols/configuration: `SKIP_PATHS` excludes generated syntaqlite artifacts. `ClangFormat` filters `['.cc', '.cpp', '.c', '.h', '.inc', '.proto']`, checks for `third_party/clang-format/clang-format`, and uses `--dry-run` or `-i`.

Dependencies/integration: plugs into `CodeFormatterBase`.

Risks/study notes: error hint points users to `tools/install-build-deps`. Paths are repo-relative and must match `CodeFormatterBase` output.

## `sources/perfetto/python/tools/code_format_gn.py`
Purpose: formatter wrapper for GN build files.

Important symbols/configuration: `GnFormat` handles `.gn` and `.gni`, runs `tools/gn format`, and supports dry-run mode.

Dependencies/integration: same shared formatter framework as other `code_format_*` modules.

Risks/study notes: requires local `tools/gn`; otherwise exits with guidance.

## `sources/perfetto/python/tools/code_format_python.py`
Purpose: Python source formatter wrapper using `yapf`.

Important symbols/configuration: `IGNORE_PATHS` skips generated protos and Chrome stdlib copies. `is_python_exec_script()` lets extensionless Python tools under `tools/` or `contrib/rust-sdk/tools/` be formatted. `Yapf.run_formatter()` selects `.venv/bin/yapf` or Windows equivalent.

Dependencies/integration: depends on local virtualenv layout and shared formatter base.

Risks/study notes: extensionless script detection reads the first line and only recognizes `#!/usr/bin/env python...`. Ignore paths are prefix-based.

## `sources/perfetto/python/tools/code_format_rust.py`
Purpose: Rust formatter wrapper using `rustfmt`.

Important symbols/configuration: uses `ROOT_DIR/buildtools/rustup` and `.cargo` as explicit `RUSTUP_HOME`/`CARGO_HOME`, targets `.rs`, and passes `--edition 2024 --unstable-features --skip-children`.

Dependencies/integration: assumes local `.cargo/bin/rustfmt` exists and integrates with the common formatter runner.

Risks/study notes: formatter invocation depends on repo-managed toolchains; missing install yields a clear presubmit-style exit.

## `sources/perfetto/python/tools/code_format_sql.py`
Purpose: SQL formatter wrapper around the `syntaqlite` formatter plus a generated Perfetto dialect library.

Important symbols/configuration: `IGNORE_DIRS` skips diff tests, metrics SQL, and copied Chrome stdlib. `_resolve_out_dir()` uses `$OUT` or generates `out/presubmits` with GN if needed. `SyntaqliteFmt.run_formatter()` builds `perfetto_fmt_dialect` with ninja, locates platform-specific shared library, then runs `syntaqlite fmt`.

Dependencies/integration: couples formatting to build artifacts, GN, ninja, and the repo’s custom SQL dialect.

Risks/study notes: formatting can fail due to missing build tools even when SQL files are syntactically fine. The dialect build step keeps formatter semantics aligned with parser grammar.

## `sources/perfetto/python/tools/code_format_ui.py`
Purpose: UI-source formatter wrappers for Prettier and ESLint.

Important symbols/configuration: `node_env()` prepends `tools` to `PATH`. `Prettier` filters to `ui/` files and applies `ui/.prettierignore`. `Eslint` requires an existing `out/ui` build because generated dependencies must exist.

Dependencies/integration: depends on `node_modules/.bin/prettier` and `eslint` inside `ui/`, plus the common formatter framework.

Risks/study notes: ESLint’s build prerequisite is easy to miss; both wrappers rely on repo-relative execution from the UI directory.

## `sources/perfetto/python/tools/code_format_utils.py`
Purpose: shared formatter framework for changed-file discovery, CLI parsing, filtering, and subprocess execution.

Important symbols/configuration: `ROOT_DIR` anchors repo-relative path handling. `CodeFormatterBase` defines `create_argparser`, extension filtering, `build_file_list` (`--all`, explicit files, or diff vs upstream), and `check_call`. `run_code_formatters()` normalizes file paths, applies `--skip`, and runs formatters sequentially.

Dependencies/integration: foundation for every `code_format_*` script.

Risks/study notes: `exts=[]` in `__init__` is a mutable default, though subclasses immediately pass explicit lists. Changed-file mode relies on Git upstream discovery and falls back to `origin/main`.

## `sources/perfetto/python/tools/cpp_blob_emitter.py`
Purpose: build-time utility that emits a C++ header embedding arbitrary bytes as `constexpr std::array<uint8_t, N>`.

Important symbols/configuration: derives symbol/include-guard names from output path, formats bytes in a stable style matching historical output, and optionally zlib-compresses the payload before embedding. CLI supports `--namespace`, `--symbol`, `--symbol-suffix`, `--include-guard`, `--gen-dir`, and `--compress`.

Dependencies/integration: intended for codegen pipelines that need binary blobs compiled into C++.

Risks/study notes: compressed output does not encode original uncompressed size, so consumers must know how to inflate it. `_format_byte_literal` contains a Python 2/3 compatibility branch even though this repo is otherwise Python 3 oriented.

## `sources/perfetto/python/tools/cpu_profile.py`
Purpose: Android CPU profiling workflow that records a trace with `linux.perf`, optionally symbolizes it, and extracts pprof profiles via `traceconv`.

Important symbols/configuration: argument parser covers sampling frequency/duration, perf events, kernel frames, process-name matching, custom config, symbol annotation suppression, and output directory. `get_perfetto_config()` builds textual trace config dynamically, `record_trace()` pushes config and manages on-device tracing, and postprocessing uses `traceconv symbolize` and `traceconv profile --perf`.

Dependencies/integration: depends heavily on `adb`, Android T+ behavior, Perfetto prebuilts, and environment variable `PERFETTO_BINARY_PATH` for symbolization.

Risks/study notes: there is a visible bug in `get_perfetto_config()` where `kernel_config` is interpolated into event blocks before it is assigned. Process matching with `ps -A` uses a fixed field offset.

## `sources/perfetto/python/tools/git_utils.py`
Purpose: helper library for Git-branch stack/parent analysis and command execution.

Important symbols/configuration: `run_command`/`run_git_command` standardize subprocess execution and locale. Branch helpers derive current branch, configured parent, children, upstream base name, ancestor/descendant sets, stack order, worktree mappings, and a parent-before-child topological sort.

Dependencies/integration: pure Git CLI wrapper library; likely reused by higher-level repo workflows.

Risks/study notes: many failure paths call `sys.exit`, so this behaves more like a script utility than a fully reusable library. Parent linkage is based on custom `branch.<name>.parent` config, not Git ancestry.

## `sources/perfetto/python/tools/heap_profile.py`
Purpose: heap profiling CLI for Android and host Linux, with trace recording, optional symbolization/deobfuscation, and pprof extraction.

Important symbols/configuration: large shared argument surface controls interval, targets by pid/name, continuous dumps, heaps, blocking behavior, SELinux/simpleperf, symbolization, and output. `linux_main()` uses `tracebox` plus `LD_PRELOAD=libheapprofd_glibc_preload.so`; Android path shells out to `perfetto`. `process_trace()` concatenates raw trace with symbol/deobfuscation packets before `traceconv profile`.

Dependencies/integration: depends on Perfetto prebuilts, `adb`, host toolchain, and multiple environment variables like `PERFETTO_BINARY_PATH`, `ANDROID_PRODUCT_OUT`, and `PERFETTO_PROGUARD_MAP`.

Risks/study notes: substantial platform branching and subprocess orchestration make it operationally complex. Many checks are front-loaded, but runtime failures are still mostly surfaced as subprocess errors.

## `sources/perfetto/python/tools/install_test_reporter_app.py`
Purpose: privileged installer for the CTS Perfetto reporter APK on a rooted/remounted Android device.

Important symbols/configuration: optionally downloads `CtsPerfettoReporterApp.apk`, parses package name and requested permissions from `aapt dump badging`, pushes a generated `privapp-permissions-<pkg>.xml`, stages the APK under `/system/priv-app`, restarts Android services, then installs it with `pm install -r -d -g -t`.

Dependencies/integration: relies on `aapt`, `adb root/remount`, and `perfetto_prebuilts.download_or_get_cached`.

Risks/study notes: invasive device mutation script; it assumes successful remount/root and manually waits for system services. There is a typo in `PERMSISION_REGEX`, though it is consistently referenced.

## `sources/perfetto/python/tools/record_android_trace.py`
Purpose: user-facing Android trace recording tool with shorthand event flags, full-config mode, sideload fallback, browser serving/opening, and optional reporter API extraction.

Important symbols/configuration: `setup_arguments()` defines short trace config flags, browser/UI URL options, sideload controls, and full-config/reporter mode. `start_trace()` probes device SDK/ABI, may push `tracebox`, launches `perfetto --background`, polls process liveness over adb, pulls the resulting `.pftrace`, and optionally serves it via a local HTTP server compatible with `ui.perfetto.dev`.

Dependencies/integration: deeply tied to `adb`, Perfetto prebuilts, browser launching, and Android filesystem conventions.

Risks/study notes: long-running adb polling tries to survive transient failures but still mixes tracing state with transport health. HTTP serving is single-file and blocks until the UI fetches the trace once.

## `sources/perfetto/python/tools/slice_breakdown.py`
Purpose: CLI wrapper around experimental slice breakdown analysis.

Important symbols/configuration: adds the repo `python` dir to `sys.path`, builds a `TraceProcessorConfig`, and dispatches to `compute_breakdown` or `compute_breakdown_for_startup` depending on `--startup-bounds`. It emits CSV to stdout or file via `--out-csv`.

Dependencies/integration: depends on `perfetto.experimental.slice_breakdown` and the normal trace processor API.

Risks/study notes: argument validation is minimal but does reject mixing startup bounds with explicit timestamps.

## `sources/perfetto/python/tools/trace_processor.py`
Purpose: tiny launcher shim for the `trace_processor_shell` prebuilt, designed to work when executed as a script or piped through bash/python.

Important symbols/configuration: `BASH_FALLBACK` embeds a bash-to-python trampoline. Main body imports `TRACE_PROCESSOR_SHELL_MANIFEST` and calls `run_perfetto_prebuilt`.

Dependencies/integration: depends on the Perfetto prebuilts subsystem.

Risks/study notes: no local logic beyond delegation; behavior is fully defined by the prebuilt launcher.

## `sources/perfetto/python/tools/tracebox.py`
Purpose: launcher shim for the `tracebox` prebuilt.

Important symbols/configuration: same bash/python trampoline structure as `tools/trace_processor.py`, but targets `TRACEBOX_MANIFEST`.

Dependencies/integration: used by other tools when sideloading or local tracing is needed.

Risks/study notes: pure delegation wrapper.

## `sources/perfetto/python/tools/traceconv.py`
Purpose: launcher shim for the `traceconv` prebuilt.

Important symbols/configuration: same self-executing trampoline pattern, calling `run_perfetto_prebuilt(TRACECONV_MANIFEST)`.

Dependencies/integration: provides a script entrypoint for trace conversion utilities used by profiling tools.

Risks/study notes: pure delegation wrapper.

## `sources/perfetto/python/tools/update_permalink.py`
Purpose: fetches an existing Perfetto UI permalink state blob, upgrades its serialized state schema stepwise, uploads the new blob to GCS, and prints a new UI URL.

Important symbols/configuration: `CURRENT_STATE_VERSION = 28`; upgrade functions mutate copied state dicts from versions 15 through 27; `bug_compatible_hash_mangling()` preserves historical object naming behavior; `upload_state()` stores JSON to `perfetto-ui-data`.

Dependencies/integration: uses unauthenticated HTTP/GCS access via `urllib`, JSON state blobs, and hard-coded UI/storage bucket conventions.

Risks/study notes: there are visible defects: `upgrade_20` is defined twice, so the first version is overwritten; `--target-version` is not typed as `int`, so a user-supplied value becomes a string and will break `range(old_state_version, new_state_version)`. SSL verification is explicitly disabled for fetch/post helpers.
