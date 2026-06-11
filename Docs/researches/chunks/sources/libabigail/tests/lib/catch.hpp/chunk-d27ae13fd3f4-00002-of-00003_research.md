## `sources/libabigail/tests/lib/catch.hpp`

This chunk is a large middle slice of Catch2’s amalgamated single-header implementation used by the repository’s tests. It contains both benchmark support and core test-runner implementation: assertion handling, command-line parsing, reporter/listing plumbing, registries, test execution context, output capture, matchers, string utilities, RNG, and platform-specific debugger/fatal-signal support.

Purpose:
- Provides embedded Catch2 runtime code for compiling/running C++ tests without depending on an external Catch2 library.
- Implements benchmark measurement/analysis when `CATCH_CONFIG_ENABLE_BENCHMARKING` is enabled.
- Implements the CLI parser and configuration plumbing used by Catch2 test binaries.
- Manages global registries for tests, reporters, exception translators, tag aliases, enum stringification, and startup exceptions.

Important symbols/configuration:
- Benchmarking:
  - `Catch::Benchmark::Benchmark`
  - `ExecutionPlan::run`
  - `SampleAnalysis`
  - `Detail::analyse`, `analyse_samples`, `bootstrap`, `resample`, `jackknife`
  - `measure_environment`, `estimate_clock_resolution`, `estimate_clock_cost`
  - CLI options: `--benchmark-samples`, `--benchmark-resamples`, `--benchmark-confidence-interval`, `--benchmark-no-analysis`, `--benchmark-warmup-time`
- Test execution:
  - `RunContext`
  - `AssertionHandler`
  - `AssertionResult`
  - `Section`
  - `TrackerContext`, `TrackerBase`, `SectionTracker`, generator tracking
- CLI/config:
  - Embedded Clara parser under `Catch::clara`
  - `makeCommandLineParser(ConfigData&)`
  - `Session`
  - `Config`
- Registries:
  - `RegistryHub`
  - `TestRegistry`
  - `ReporterRegistry`
  - `ExceptionTranslatorRegistry`
  - `TagAliasRegistry`
  - `StartupExceptionRegistry`
  - `EnumValuesRegistry`
- Utilities:
  - `StringRef`, `ReusableStringStream`, `SimplePcg32`
  - `ErrnoGuard`
  - `RedirectedStreams`, `OutputRedirect`, `TempFile`
  - string matchers, floating-point matchers, exception matchers
- Platform/config macros visible:
  - `CATCH_IMPL`
  - `CATCH_CONFIG_ENABLE_BENCHMARKING`
  - `CATCH_CONFIG_USE_ASYNC`
  - `CATCH_CONFIG_DISABLE_EXCEPTIONS`
  - `CATCH_CONFIG_NEW_CAPTURE`
  - `CATCH_CONFIG_EXPERIMENTAL_REDIRECT`
  - `CATCH_CONFIG_WINDOWS_SEH`
  - `CATCH_CONFIG_POSIX_SIGNALS`
  - `CATCH_CONFIG_COLOUR_WINDOWS`
  - `CATCH_CONFIG_COLOUR_ANSI`
  - `CATCH_CONFIG_NOSTDOUT`
  - platform branches for Linux, macOS/iPhone, Windows/MSVC, MinGW, Android.

Dependencies:
- Standard C++ library: algorithms, vectors, strings, streams, memory, random, regex, chrono, math, exceptions, type traits, sets/maps.
- Platform APIs:
  - Linux: `/proc/self/status`, `isatty`, POSIX signals, `unistd.h`.
  - Windows: console attributes, SEH/vectored exception handling, debug APIs, CRT leak detection.
  - macOS/iPhone: debugger detection through `sysctl` on AppleClang paths.
  - Android: optional `__android_log_write`.
- Catch2 internal types declared elsewhere in the amalgamated header, such as `IConfig`, `ConfigData`, `TestCase`, `IStreamingReporter`, `Totals`, `Timer`, `ResultWas`, `SourceLineInfo`, and assertion/matcher interfaces.

Integration role:
- This file is test infrastructure, not libabigail production implementation.
- Test binaries can include this header with `CATCH_IMPL` to get the runtime implementation.
- Registered tests are stored in `TestRegistry`; `Session` parses CLI arguments, builds `Config`, optionally lists tests/tags/reporters, then executes tests through `RunContext`.
- Assertions report through `IResultCapture` into the active reporter.
- Sections and generators are coordinated by tracker objects so Catch2 can rerun test cases for section/generator combinations.
- Benchmarks integrate with result capture through `benchmarkPreparing`, `benchmarkStarting`, `benchmarkEnded`, and `benchmarkFailed`.

Risks:
- This is vendored third-party code; local edits can make the embedded Catch2 diverge from upstream and complicate test-framework behavior.
- The file contains many platform-specific branches. Changes can silently affect only some compilers/OSes.
- Benchmark analysis uses random resampling and clock calibration; results are environment-sensitive.
- Global/static singletons and registries are central to Catch2 behavior. Lifetime/order changes can break startup registration or teardown.
- Signal/SEH handling and output redirection touch process-global state, file descriptors, signal handlers, console state, and streams.
- `CATCH_CONFIG_DISABLE_EXCEPTIONS`, `CATCH_CONFIG_NEW_CAPTURE`, async benchmarking, and colour/platform macros substantially alter behavior at compile time.
- The visible Clara parser uses a fixed `ParserInfo parseInfos[512]` with an assertion that total parsers are below 512.

Study notes:
- Treat this as a bundled Catch2 implementation slice. When debugging tests, map failures through `Session -> TestGroup -> RunContext -> AssertionHandler/Section`.
- For benchmark behavior, follow `Benchmark::run()` into `prepare()`, `ExecutionPlan::run()`, and `Detail::analyse()`.
- For CLI behavior, inspect `makeCommandLineParser`; this chunk defines most visible test-runner flags.
- For test discovery/order, inspect `TestRegistry`, `sortTests`, `filterTests`, and `TestHasher`.
- For output differences between environments, check reporter configuration, colour selection, and stdout/stderr redirection branches.
- For fatal crashes in tests, inspect `FatalConditionHandler` and platform-specific signal/SEH handlers.
