# Research: sources/cmake/Source/CTest/cmCTestBuildHandler.cxx

## Purpose
Implements the build-phase execution and reporting engine for CTest dashboards. It runs the build command, scrapes warnings/errors from streamed output or launcher fragments, generates `Build.xml`, and attaches instrumentation metadata.

## Important APIs/Data Structures
- Static regex tables `cmCTestErrorMatches`, `cmCTestErrorExceptions`, `cmCTestWarningMatches`, `cmCTestWarningExceptions`, and `cmCTestWarningErrorFileLine`.
- `ProcessHandler()` is the top-level build workflow.
- `PopulateCustomVectors()` imports user customization from `CTEST_CUSTOM_*`.
- `GetMakeCommand()` resolves configuration placeholders in the build command.
- `RunMakeCommand(...)` executes the build with `cmUVProcessChain`, streaming output through `ProcessBuffer()`.
- `ProcessBuffer()` chunk-splits into lines, tracks progress ticks, stores raw logs, and accumulates error/warning context.
- `ProcessSingleLine()` applies regex classification after stripping ANSI color codes.
- XML emitters: `GenerateXMLHeader()`, `GenerateXMLLaunched()`, `GenerateXMLLogScraped()`, `GenerateInstrumentationXML()`, `GenerateXMLFooter()`.
- Nested `LaunchHelper` configures `CTEST_LAUNCH_LOGS` and custom warning matcher files for launcher-based reporting.
- Core state includes regex vectors, `ErrorsAndWarnings`, pre/post-context buffers, totals/quotas, launcher directory, and build timestamps.

## Control Flow
`ProcessHandler()` checks remaining dashboard time, compiles file/line regexes, resolves build command and directory, loads built-in plus user custom regexes, simplifies source/build directory prefixes for output, captures start time, and runs the build unless `ShowOnly` is set. After execution it normalizes stored text, opens the resulting XML, emits either launcher-fragment XML or scraped log XML, appends instrumentation snippets, emits footer metadata, and reports aggregate warning/error counts.

`RunMakeCommand()` parses the build command, optionally enables launcher support, starts a `cmUVProcessChain`, decodes stdout/stderr incrementally, feeds both streams into `ProcessBuffer()`, enforces an optional timeout, and handles process-exit, spawn-failure, and nonzero-return cases. When launchers are enabled, it can synthesize a top-level launcher XML error only if granular fragments were not produced.

`ProcessBuffer()` line-buffers arbitrary chunks, classifies complete lines, records matched errors/warnings along with pre/post context, prints progress tick characters, and always writes raw output to the build log. `GenerateXMLLogScraped()` then turns those buffered findings into `<Error>`/`<Warning>` entries and tries to recover source file and line numbers with dedicated regexes.

## Dependencies
- Core CTest runtime: `cmCTest`, `cmCTestLaunchReporter`, `cmCTestGenericHandler`.
- Process and async I/O: libuv wrappers `cmUVProcessChain`, `cmUVStream`, `cmUVHandlePtr`.
- Regex/string helpers: `cmsys::RegularExpression`, `cmStringReplaceHelper`, `cmList`.
- Filesystem/XML/logging helpers: `cmGeneratedFileStream`, `cmsys::Directory`, `cmXMLWriter`.
- Instrumentation/JSON support: `cmInstrumentation`, `cmInstrumentationQuery`, `cmJSONState`.

## Integration Points
- Consumes CTest configuration entries such as `MakeCommand`, `BuildDirectory`, `SourceDirectory`, `UseLaunchers`, and current tag/binary dir.
- Reads user customizations from `CTEST_CUSTOM_*` variables through `PopulateCustomVectors()`.
- Produces dashboard-facing `Build.xml` plus optional launcher fragment XML under `Testing/<tag>/Build`.
- Integrates build instrumentation snippets into dashboard XML on a per-target and per-command basis.

## Risks
- Regex-based scraping is inherently fragile across toolchains, locales, and compiler output format changes.
- The handler mixes execution, parsing, quota enforcement, XML generation, and instrumentation concerns in one large implementation, increasing regression surface.
- Separate stdout/stderr queues plus chunked decoding mean subtle ordering and buffering issues can affect classification and context capture.
- Launcher and non-launcher paths produce build findings differently; keeping them behaviorally aligned is nontrivial.

## Test/Build Signals
High-value signals include dashboard tests for launcher and non-launcher modes, custom warning/error regexes, ANSI-colored compiler output, file/line extraction, timeout handling, nonzero build exits, and instrumentation snippet emission. Aggregate warning/error counts and generated `Build.xml` structure are core acceptance signals.
