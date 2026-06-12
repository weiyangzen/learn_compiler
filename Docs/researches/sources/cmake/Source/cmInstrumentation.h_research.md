# Research: sources/cmake/Source/cmInstrumentation.h

## Purpose
Declares the instrumentation service object that manages query state, snippet emission, collection hooks, trace output, and CDash preparation.

## Important APIs/Data Structures
- Public lifecycle/API methods cover query loading, command/test instrumentation, hook collection, daemon spawning, lock handling, and CDash/data directory access.
- `LoadQueriesAfter` and `LatestOrOldest` enums parameterize command wrapping and timestamp-based file lookup.
- Internal state stores directories, active query options/hooks/callbacks, queued configure snippets, custom content, system-information caches, and two `cmFileLock` instances.

## Control Flow
The class is stateful across a CMake invocation. Callers load queries, instrument commands or tests, and later trigger collection hooks. Private helpers isolate JSON writing, system-info insertion, suffix generation, trace creation, and file-lock acquisition.

## Dependencies
Depends on `cmFileLock`, `cmInstrumentationQuery`, `cmStateTypes`, JsonCpp, `cm::optional`, and forward-declares `cmGlobalGenerator`.

## Integration Points
This is the shared contract used by command handlers and runtime wrappers such as install/build/test instrumentation logic.

## Risks
The large public surface means many methods are order-sensitive. Query state, snippet buffering, and lock ownership are all retained on the object, so reentrancy and lifetime assumptions matter.

## Test/Build Signals
The API suggests strong need for end-to-end tests covering query loading, snippet emission, hooks, locking, and trace/CDash export.
