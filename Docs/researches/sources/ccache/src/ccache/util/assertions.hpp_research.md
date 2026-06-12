# Research: sources/ccache/src/ccache/util/assertions.hpp

## Purpose
Defines ccache’s assertion macros and the declaration for the shared assertion failure handler.

## Important APIs/data structures
Defines `CCACHE_FUNCTION`, `ASSERT`, `DEBUG_ASSERT`, and declares `util::handle_failed_assertion`.

## Control flow
`ASSERT` expands to a runtime check that always calls the fatal handler on failure. `DEBUG_ASSERT` compiles away under `NDEBUG` and aliases `ASSERT` otherwise.

## Dependencies
Only basic size/path headers are required at declaration time.

## Integration points
Used broadly across storage and util code. It is a project-wide invariant mechanism, not a local helper.

## Risks
Because `ASSERT` stays active in release builds, developers must reserve it for conditions that truly indicate unrecoverable internal corruption or programmer error.

## Test/build signals
The macro policy differs from standard C `assert`, which is an important design signal for anyone reading failure behavior in production logs or crashes.
