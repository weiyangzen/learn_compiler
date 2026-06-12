# Research: sources/cmake/Source/cmInstrumentation.cxx

## Purpose
Implements CMake's instrumentation backend: query loading, snippet generation for configure/build/test/install activity, hook-driven collection, CDash preparation, Google trace generation, and process/file locking.

## Important APIs/Data Structures
- `LoadQueries`, `ReadJSONQueries`, `ReadJSONQuery`, `WriteJSONQuery`, `AddHook`, and `AddOption` manage the active instrumentation configuration.
- `InstrumentCommand(...)` and `InstrumentTest(...)` wrap command execution and write snippet JSON files with timing, system, and command metadata.
- `CollectTimingData(...)`, `SpawnBuildDaemon()`, and `CollectTimingAfterBuild(...)` implement hook execution and post-build collection.
- Internal state includes query options/hooks/callbacks, `configureSnippetData`, custom content, build/index locks, and directories under `.cmake/instrumentation/v1`.

## Control Flow
Construction derives query, data, and CDash directories and may immediately load queries. Query loading clears previous state and reads JSON query files from build-local, generated, and user config directories. Instrumented command execution captures pre-state, runs the callback, optionally reloads queries for configure/build transitions, appends timing/system/extra metadata, and writes per-command snippets. Collection then claims an index file under lock, gathers snippets newer than the previous index, optionally writes a Google trace, writes the new index JSON, runs callbacks, optionally copies data into the CDash layout, deletes consumed snippets, and prunes old content/trace files.

## Dependencies
Key dependencies are `cmInstrumentationQuery`, `cmJSONState`, JsonCpp, `cmFileLock`, `cmGeneratorTarget`, `cmGlobalGenerator`, `cmsys::SystemInformation`, `cmUVProcessChain`, `cmSystemTools`, `cmCryptoHash`, and `cmTimestamp`.

## Integration Points
This file sits at the center of instrumentation. It is used by command handlers, install/build/test wrappers, generated query files, and CDash export flow. It also depends on target metadata from the global generator to emit target content and trace annotations.

## Risks
There is substantial filesystem and process coordination: stale locks, partially written files, missing queries, or callback failures can disrupt collection. Build instrumentation is special-cased through a detached daemon because the build system itself is the long-running parent process. Semantics also shift when configure generates a query mid-run.

## Test/Build Signals
Important coverage areas are query directory precedence, `CDashSubmit`/`CDashVerbose` option interactions, dynamic vs. static system information, configure-to-generate snippet flushing, hook gating, lock behavior, trace thread assignment, and CDash snippet bucketing by role.
