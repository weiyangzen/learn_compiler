## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/lttng_live_server.py`
Purpose: a Python mock LTTng-live relay used by tests, covering protocol decode/encode, trace/index/metadata modeling, session state, and a single-client TCP server/process wrapper. Important symbols: `_LttngLiveViewerProtocolCodec`, `LttngTrace`, `LttngTracingSessionDescriptor`, `_LttngLiveViewerSession`, `LttngLiveServer`, `LttngLiveServerProcess`, plus JSON-driven helpers like `_split_metadata_sections()` and `_session_descriptors_from_path()`. Dependencies/integration: uses `tjson` for typed config parsing, raw `struct` layouts for protocol ABI, filesystem trace/index files, and `multiprocessing` for background test servers. Risks/study notes: protocol behavior is version-sensitive (`server_minor_version` gates v2.4 vs v2.15 session-info encoding); delayed-stream support is subtle, and `_get_stream_infos_ready_for_announcement()` appears to ignore a caller-supplied current timestamp, while `get_new_stream_infos` is not scoped by `cmd.tracing_session_id`, so this file is the main place to inspect for timing/order bugs.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-2.15.json`
Purpose: session config defining two relay-advertised tracing sessions with the same name/host but different IDs, pointing at `kernel` and `ust` traces under the `2/...` dataset. Important configuration: `name`, `id`, `hostname`, timer/client counts, and one `traces[].path` each; no metadata splitting or beacons. Integration role: consumed by `LttngLiveServer.from_config_file()`, then used by `test_live.py` to validate client-side multi-domain merging and v2.15 listing/attach behavior. Study note: the JSON does not encode protocol version directly; the `2.15` naming is only test selection/context.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-inverse-2.15.json`
Purpose: same logical multi-domain setup as `multi-domains-2.15.json`, but with `ust` listed before `kernel`. Important configuration: identical shared session name/host, distinct IDs, reversed trace path order. Integration role: intended to stress ordering stability when the relay advertises domains in the opposite order. Study note: useful when checking whether client ordering depends on announcement order instead of trace content/timestamps.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains-inverse.json`
Purpose: v1-style multi-domain config using dataset `1/...`, again reversing `ust`/`kernel` order. Important configuration: duplicate session name `multi-domains`, IDs `0` and `1`, one trace per descriptor. Integration role: paired with comparison tests against `src.ctf.fs` to ensure live ordering matches filesystem parsing even when relay-side session order is inverted. Study note: trace format comes from on-disk metadata, not this file.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/multi-domains.json`
Purpose: baseline multi-domain config for dataset `1/...`, advertising `kernel` then `ust`. Important configuration: same-name/same-host dual-session setup, minimal fields only. Integration role: drives attach/list/compare tests that expect the consumer to merge domains into one logical session. Risk note: same-name multi-session configs are intentionally ambiguous server-side, so client-side grouping logic is what gets exercised.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/new-streams.json`
Purpose: config for testing late stream discovery during an inactivity window. Important configuration: one session with two traces, `first-trace` created at timestamp `0` and given beacons on `first_trace_stream_0`, and `second-trace` created later at `80`. Integration role: exercises `has_new_data_stream` signaling plus subsequent `get new stream infos` handling in the live source. Risk note: beacon map keys must match actual data stream filenames for the injected inactivity entries to land in the right index.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/rate-limited.json`
Purpose: minimal session config for a trace used with server-side packet-data response throttling. Important configuration: single `trace-with-index` session/trace, no extra beacons or metadata sections. Integration role: paired with `max_query_data_response_size` in tests to verify the client handles partial packet reads. Study note: the JSON itself is plain; the interesting behavior is activated by server constructor arguments.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/split-metadata.json`
Purpose: config for simulating metadata arriving in multiple sections, including an empty section. Important configuration: one trace, empty `beacons` object, and `metadata-sections` with line/timestamp checkpoints plus the `"empty"` sentinel between concrete sections. Integration role: drives `_parse_metadata_sections_config()` and `_split_metadata_sections()` to emulate relay responses where metadata temporarily exists but has zero payload. Risk note: section line numbers and timestamps must be strictly increasing or the parser asserts.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/stored-values.json`
Purpose: split-metadata config aimed at metadata evolution that requires more stored-value slots in the reader. Important configuration: one `stored-values` trace and a two-part `metadata-sections` sequence with an empty section inserted before line `37`. Integration role: used after generating a synthetic trace from `.mctf`, then attached through the faux relay. Study note: like `split-metadata.json`, behavior depends on metadata section boundaries rather than any special server flag.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/test_live.py`
Purpose: end-to-end pytest coverage for the mock relay plus the `src.ctf.lttng-live` component. Important symbols: `_lttng_live_server()` context manager, `_convert_attach()` helper, and tests for session listing, attach/consume flows, ordering parity with `src.ctf.fs`, stored-values metadata growth, delayed new streams, and invalid metadata handling. Dependencies/integration: uses `bt2`, `mctf`, `pytest`, `bt_tests_utils`, and `LttngLiveServerProcess`; several tests generate traces at runtime before serving them. Risks/study notes: these tests are the best index of intended server semantics; they also show protocol-version expectations (`max_minor_version`, MIP version) and cleanup behavior when clients fail to disconnect cleanly.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/test_query_live.py`
Purpose: negative test for query APIs without required parameters. Important symbols: parameterized `test_no_params` over `"sessions"` and `"babeltrace.support-info"`. Integration role: asserts the live source reports a map-parameter validation error through `bt2.QueryExecutor`. Study note: this is narrow but useful for locating query-layer argument validation behavior.

## `sources/babeltrace/tests/python-plugin-provider/bt_plugin_test_python_plugin_provider.py`
Purpose: tiny Python plugin module used to verify plugin discovery/metadata extraction. Important symbols: `MyIter`, `MySource`, `MyFilter`, `MySink`, and `bt2.register_plugin(..., "sparkling", ...)`. Dependencies/integration: relies on `bt2` decorator-based component registration and is loaded by path in the companion test. Study note: component classes are intentionally no-op; the interesting surface is plugin metadata and class exposure.

## `sources/babeltrace/tests/python-plugin-provider/test_python_plugin_provider.py`
Purpose: validates that a Python plugin file can be discovered and introspected correctly. Important symbols: `bt2.find_plugins_in_path`, assertions over plugin metadata/version/license and the three component-class maps. Integration role: black-box provider test for Babeltrace’s Python plugin loader. Study note: good reference for the expected shape of discovered plugin objects.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_benchmark.hpp`
Purpose: main Catch2 benchmark front-end, defining `Benchmark` execution and user macros. Important symbols: `Benchmark::prepare()`, `Benchmark::run()`, assignment operator that installs the callable and immediately executes it, and `BENCHMARK`/`BENCHMARK_ADVANCED` macro families. Dependencies/integration: ties config/context/result capture to benchmark environment measurement, execution plans, analysis, and exception reporting. Risk note: benchmark execution is side-effectful at assignment time, and the macros expand to `if (...) BenchmarkName = ...`, so debugging control flow starts here.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_benchmark_all.hpp`
Purpose: umbrella include for all benchmarking headers. Important configuration: just an include list that must track the benchmark subtree. Integration role: convenience API for consumers willing to pay higher compile-time cost. Study note: any newly added benchmark header should be mirrored here.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_chronometer.cpp`
Purpose: out-of-line destructor definition for the polymorphic chronometer base. Important symbol: `Detail::ChronometerConcept::~ChronometerConcept() = default`. Integration role: anchors the vtable in one TU. Study note: no logic here; real behavior is in the header.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_chronometer.hpp`
Purpose: runtime timing adapter used by benchmark callables. Important symbols: `Detail::ChronometerConcept`, `ChronometerModel<Clock>`, and `Chronometer::measure()` overload dispatch between nullary and indexed callables. Dependencies/integration: used by `BenchmarkFunction`, `ExecutionPlan`, and `run_for_at_least` to standardize timed loops with optimizer barriers. Risk note: raw polymorphic pointer plus callable-shape dispatch makes this a key place to inspect if benchmark lambdas measure differently than expected.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_clock.hpp`
Purpose: defines canonical benchmark duration/time-point aliases. Important symbols: `IDuration`, `FDuration`, `TimePoint<Clock>`, `default_clock`. Integration role: shared type vocabulary across the benchmark subsystem. Study note: all higher-level stats and plans are expressed in nanoseconds or floating nanoseconds from here.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_constructor.hpp`
Purpose: raw-storage helpers for constructor/destructor benchmarks. Important symbols: `Detail::ObjectStorage<T, Destruct>`, `storage_for`, `destructable_object`, placement `construct()`, and optional manual `destruct()`. Dependencies/integration: supports benchmarking object lifecycle costs without ordinary automatic storage semantics. Risk note: this code manually manages lifetimes and uses `reinterpret_cast`/placement new, so aliasing and double-destruction rules matter.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_environment.hpp`
Purpose: simple structs for measured clock characteristics. Important symbols: `EnvironmentEstimate` and `Environment`. Integration role: passed from environment measurement into benchmark planning and sample correction. Study note: `clock_resolution` and `clock_cost` are both modeled as estimates with outlier summaries.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_estimate.hpp`
Purpose: generic confidence-interval container. Important symbol: `Estimate<Type> { point, lower_bound, upper_bound, confidence_interval }`. Integration role: reused for benchmark mean/stddev and related reporting. Study note: purely structural, no math here.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_execution_plan.hpp`
Purpose: stores the chosen sampling plan and executes it. Important symbols: `ExecutionPlan::run()`, `iterations_per_sample`, `estimated_duration`, `warmup_time`, `warmup_iterations`. Dependencies/integration: runs warmup via `run_for_at_least`, measures each sample with `ChronometerModel`, subtracts measured clock cost, and returns per-iteration `FDuration`s for analysis. Risk note: negative post-correction sample times are clamped to zero.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_optimizer.hpp`
Purpose: compiler-specific anti-optimization helpers for benchmarking. Important symbols: `keep_memory`, `Detail::optimizer_barrier`, `deoptimize_value`, and `invoke_deoptimized`. Dependencies/integration: called around timed loops and benchmark function invocations to reduce dead-code elimination. Risk note: the MSVC branch mixes `_MSC_VER` and `_MSVC_VER`, so the pragma on/off guards look fragile in this snapshot.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_outlier_classification.hpp`
Purpose: POD describing outlier counts. Important symbol: `OutlierClassification` with mild/severe high/low counters and `total()`. Integration role: embedded in environment estimates and sample-analysis outputs. Study note: classification thresholds are computed elsewhere.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/catch_sample_analysis.hpp`
Purpose: bundles analysed benchmark samples and summary stats. Important symbols: `SampleAnalysis.samples`, `mean`, `standard_deviation`, `outliers`, `outlier_variance`. Integration role: return type of detailed sample analysis. Study note: this is the handoff object from numeric analysis to reporter-facing stats.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_analyse.cpp`
Purpose: converts raw `FDuration` samples into `SampleAnalysis`, with or without expensive resampling analysis. Important symbols: `Detail::analyse`, `wrap_estimate`, and the `benchmarkNoAnalysis()` fast path. Dependencies/integration: depends on `analyse_samples()` and `classify_outliers()` from `catch_stats.cpp`, and is called by `Benchmark::run()`. Risk note: the no-analysis path computes a simple mean and assumes at least one sample.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_analyse.hpp`
Purpose: declaration for benchmark sample analysis. Important symbol: `Detail::analyse(const IConfig&, FDuration*, FDuration*)`. Integration role: thin API boundary between execution and reporting. Study note: signature exposes mutable pointer ranges rather than containers.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_benchmark_function.cpp`
Purpose: supplies default construction and virtual destructor plumbing for the custom callable wrapper. Important symbols: `do_nothing`, `BenchmarkFunction::callable::~callable()`, default `BenchmarkFunction()` initialization. Integration role: ensures an empty benchmark function still has a consistent callable target. Study note: default state intentionally measures a no-op.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_benchmark_function.hpp`
Purpose: fixed-overhead callable erasure for benchmarks, replacing `std::function`. Important symbols: `BenchmarkFunction`, nested `callable`/`model<Fun>`, and `is_related_v`. Dependencies/integration: bridges arbitrary user lambdas into `Chronometer`-based execution while avoiding small-buffer-optimization variability. Risk note: heap allocation is always used, trading performance for predictability.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_benchmark_stats.hpp`
Purpose: reporter-facing benchmark stats payload. Important symbols: `BenchmarkInfo` and `template <class Dummy> struct BenchmarkStats`. Integration role: populated in `catch_benchmark.hpp` and consumed by result capture/reporters. Study note: the dummy template parameter is retained only for backward compatibility.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_benchmark_stats_fwd.hpp`
Purpose: forward declaration for `BenchmarkStats` with its default duration type. Important symbol: `template <typename Duration = Benchmark::FDuration> struct BenchmarkStats;`. Integration role: avoids repeated forward declarations with default args across headers. Study note: this is a compatibility/support header.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_complete_invoke.hpp`
Purpose: normalizes invocation of callables that may return `void`. Important symbols: `CompleteType`, `CompleteInvoker`, `complete_invoke`, and `Benchmark::user_code`. Dependencies/integration: used by timing and benchmark setup so callers can handle `void` and non-`void` uniformly. Study note: `user_code` is also the exception boundary around benchmark prep/run in the front-end.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_estimate_clock.hpp`
Purpose: measures and caches benchmark-environment characteristics such as clock resolution and `Clock::now()` cost. Important symbols: constants like `warmup_iterations`, `minimum_ticks`, `estimate_clock_resolution()`, `estimate_clock_cost()`, and `measure_environment()`. Dependencies/integration: feeds `Benchmark::prepare()` and `ExecutionPlan::run()` with correction inputs. Risk note: the measured `Environment` is cached in a static `unique_ptr`, so it is process-global for a given template instantiation.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_measure.hpp`
Purpose: one-shot timing helper around arbitrary callables. Important symbol: `Detail::measure<Clock>(fun, args...)`. Dependencies/integration: used by `run_for_at_least` and environment measurement. Study note: returns both elapsed time and the callable result via `Timing`.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_repeat.hpp`
Purpose: turns a nullary function into a callable that runs it `k` times. Important symbols: `repeater<Fun>` and `repeat(Fun&&)`. Integration role: used for warmup and repeated timing of simple operations like `Clock::now()`. Study note: minimal adapter, but central to avoiding repeated lambda boilerplate.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_run_for_at_least.cpp`
Purpose: defines the exception thrown when benchmark work appears optimized away. Important symbols: `optimized_away_error` and `throw_optimized_away_error()`. Integration role: called by the templated loop in the header when iteration growth never reaches the target duration. Study note: this is the diagnostic path for “benchmark vanished” failures.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_run_for_at_least.hpp`
Purpose: adaptive runner that doubles iteration counts until a minimum duration is met. Important symbols: `measure_one`, `run_for_at_least_argument_t`, and `run_for_at_least()`. Dependencies/integration: works with either `int`-accepting or `Chronometer`-accepting callables and underpins warmup, environment estimation, and benchmark planning. Risk note: iteration growth stops at `1 << 30`, after which it throws.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_stats.cpp`
Purpose: numeric/statistical core for benchmark analysis. Important symbols: `weighted_average_quantile`, `classify_outliers`, `mean`, `bootstrap`, `analyse_samples`, plus helper algorithms for resampling, jackknife, inverse error function, and normal quantiles. Dependencies/integration: fed by `catch_analyse.cpp` to compute confidence intervals and outlier variance, optionally using `std::async` when `CATCH_CONFIG_USE_ASYNC` is enabled. Risk note: several algorithms mutate or partially reorder sample buffers in place, so callers must treat ranges as scratch space.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_stats.hpp`
Purpose: declarations for the benchmark statistics toolkit. Important symbols: `sample`, `bootstrap_analysis`, and the various quantile/outlier/bootstrap function declarations. Integration role: shared interface for statistical analysis across the benchmark subsystem. Study note: the public API is low-level pointer-range based.

## `sources/babeltrace/tests/utils/catch2/catch2/benchmark/detail/catch_timing.hpp`
Purpose: generic timing-result container. Important symbols: `template <typename Result> struct Timing` and `TimingOf<Func, Args...>`. Integration role: standard return type for `measure`, `measure_one`, and `run_for_at_least`. Study note: couples elapsed duration, result value, and iteration count in one object.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_all.hpp`
Purpose: full Catch2 umbrella header. Important configuration: exhaustive include list spanning benchmarking, generators, interfaces, reporters, and internal machinery. Integration role: convenience include for consumers/tests that want all Catch2 APIs in one header. Risk note: compile-time cost is explicitly acknowledged in the file comment.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_approx.cpp`
Purpose: implementation of Catch2’s approximate floating-point comparison helper. Important symbols: `marginComparison`, `Approx::toString()`, `Approx::equalityComparisonImpl()`, `setMargin()`, `setEpsilon()`, and `_a` literals. Dependencies/integration: uses `CATCH_ENFORCE` for parameter validation and `StringMaker` plumbing for reporter output. Study note: infinity is handled by suppressing `fabs`-style subtraction in the scaled-margin path.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_approx.hpp`
Purpose: public API for approximate comparisons in assertions. Important symbols: `Approx`, comparison operators, mutators `epsilon()/margin()/scale()`, and literal declarations. Integration role: used directly in test assertions and converted through `StringMaker<Approx>`. Risk note: accepted operand types are anything constructible to `double`, so implicit narrowing is part of the design.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_assertion_info.hpp`
Purpose: stores static metadata about an assertion site. Important symbol: `AssertionInfo { macroName, lineInfo, capturedExpression, resultDisposition }`. Integration role: paired with runtime data in `AssertionResult`. Study note: this is the immutable descriptor side of assertion reporting.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_assertion_result.cpp`
Purpose: implements assertion-result formatting and success/failure queries. Important symbols: `AssertionResultData::reconstructExpression()`, `AssertionResult::isOk()`, `getExpression()`, `getExpandedExpression()`, and source/message accessors. Dependencies/integration: combines `AssertionInfo`, lazy expressions, and suppression rules for reporter consumption. Study note: reconstructed expressions are cached lazily.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_assertion_result.hpp`
Purpose: public structures for assertion outcomes. Important symbols: `AssertionResultData` and `AssertionResult`. Integration role: central result object passed through Catch2’s assertion/reporting pipeline. Study note: default construction is disabled, forcing complete initialization.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_case_sensitive.hpp`
Purpose: tiny enum expressing case-sensitivity choice. Important symbol: `enum class CaseSensitive { Yes, No };`. Integration role: shared option type across matching/parsing code. Study note: pure type definition.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_config.cpp`
Purpose: implements Catch2 runtime configuration assembly. Important symbols: `Config::Config`, reporter-spec defaulting/fixup, Bazel environment support (`readBazelEnvVars()`), and the many `IConfig` accessors. Dependencies/integration: ties together CLI-derived `ConfigData`, reporter parsing, test-spec parsing, environment variables, and later session execution. Risk note: Bazel env vars can override CLI-derived filters/output/sharding, so unexpected environment state changes behavior here.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_config.hpp`
Purpose: declares Catch2’s configuration model. Important symbols: `ProcessedReporterSpec`, `ConfigData`, and `Config` implementing `IConfig`. Integration role: foundation for CLI parsing, session setup, reporter creation, benchmark settings, sharding, and exit-guard handling. Study note: benchmark-related knobs (`benchmarkSamples`, `benchmarkResamples`, `benchmarkWarmupTime`, etc.) live here.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_get_random_seed.cpp`
Purpose: exposes the active Catch2 RNG seed from current context. Important symbol: `getSeed()`. Dependencies/integration: reaches through `getCurrentContext().getConfig()->rngSeed()`. Study note: tiny adapter, but useful for deterministic repro reporting.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_get_random_seed.hpp`
Purpose: declaration for retrieving the active RNG seed. Important symbol: `std::uint32_t getSeed();`. Integration role: public utility API. Study note: no state here; implementation depends on current global context.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_message.cpp`
Purpose: implements scoped messages and `CAPTURE` plumbing. Important symbols: `ScopedMessage`, `Capturer`, `captureValue()`, and the parser that splits captured variable names while respecting brackets/quotes. Dependencies/integration: talks to `IResultCapture` to push/pop scoped messages around assertions. Risk note: the capture-name parser is manual and assertion-heavy, so malformed macro arguments surface here.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_message.hpp`
Purpose: public message/capture API and related macros. Important symbols: `MessageStream`, `MessageBuilder`, `ScopedMessage`, `Capturer`, and user macros `INFO`, `WARN`, `CAPTURE`, plus prefixed variants. Integration role: front-end for attaching contextual diagnostics to assertions. Study note: macro behavior changes based on `CATCH_CONFIG_PREFIX_MESSAGES` and `CATCH_CONFIG_DISABLE`.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_registry_hub.cpp`
Purpose: singleton-backed registry hub for reporters, tests, translators, tag aliases, startup exceptions, and enum values. Important symbols: internal `RegistryHub`, `getRegistryHub()`, `getMutableRegistryHub()`, `cleanUp()`, `translateActiveException()`. Dependencies/integration: central mutable state used during registration and execution. Study note: startup exceptions are stored rather than thrown during global initialization.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_section_info.hpp`
Purpose: section metadata types for nested test execution/reporting. Important symbols: `SectionInfo` and `SectionEndInfo`. Integration role: carries section name/source and end-of-section assertion/duration totals. Study note: constructor ignores the optional long-description argument for CLI usability.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_session.cpp`
Purpose: top-level Catch2 application/session runner. Important symbols: `Session`, reporter preparation, `TestGroup`, guard-file setup/teardown, CLI handling, list mode, sharding, and exit-code policy. Dependencies/integration: consumes `Config`, registry hubs, reporters, run context, and startup exception registry to execute tests end-to-end. Risk note: session is effectively singleton-only, and guard-file teardown happens only on normal completion paths.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_session.hpp`
Purpose: public declaration of Catch2’s `Session` driver and standard exit codes. Important symbols: `Session`, `run/applyCommandLine/useConfigData/config()`, and constants like `NoTestsRunExitCode` and `TestFailureExitCode`. Integration role: canonical embedding API for standalone test executables. Study note: the templated `run(argc, argv)` wraps parse then execute.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_tag_alias.hpp`
Purpose: stores a registered tag alias and where it came from. Important symbol: `TagAlias { tag, lineInfo }`. Integration role: used by the tag-alias registry/parser. Study note: simple value object.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_tag_alias_autoregistrar.cpp`
Purpose: runtime for automatic tag-alias registration at static initialization. Important symbol: `RegistrarForTagAliases` constructor. Dependencies/integration: registers with `getMutableRegistryHub()` and converts construction-time failures into startup exceptions. Study note: mirrors Catch2’s broader “don’t throw from globals” policy.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_tag_alias_autoregistrar.hpp`
Purpose: declaration and macro for auto-registering tag aliases. Important symbols: `RegistrarForTagAliases` and `CATCH_REGISTER_TAG_ALIAS`. Integration role: macro front-end used in user code to add aliases at static scope. Study note: warning-suppression wrappers are part of the macro contract.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_template_test_macros.hpp`
Purpose: user-facing macro layer for template-based test cases. Important symbols: `TEMPLATE_TEST_CASE`, `TEMPLATE_PRODUCT_TEST_CASE`, `TEMPLATE_LIST_TEST_CASE`, and prefixed/disabled/MSVC variants. Dependencies/integration: maps user syntax onto internal registry/preprocessor machinery. Risk note: this header deliberately leaks a GCC warning suppression for older compilers because local suppression was insufficient.

## `sources/babeltrace/tests/utils/catch2/catch2/catch_test_case_info.cpp`
Purpose: implements test-case metadata parsing, especially tags and special properties. Important symbols: `parseSpecialTag`, `enforceNotReservedTag`, `TestCaseInfo` constructor, `addFilenameTag()`, `tagsAsString()`, and ordering/comparison helpers. Dependencies/integration: normalizes tags into backing storage, marks hidden/throws/benchmark/etc. properties, and feeds registry/filtering code. Risk note: tag parsing is strict and assertion-heavy; merged hidden tags like `[.foo]` are split semantically into hidden plus `foo`.
