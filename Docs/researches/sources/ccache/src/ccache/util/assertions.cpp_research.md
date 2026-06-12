# Research: sources/ccache/src/ccache/util/assertions.cpp

## Purpose
Implements the fatal assertion failure handler used by ccache’s always-on `ASSERT` macro.

## Important APIs/data structures
The only exported function is `util::handle_failed_assertion`.

## Control flow
On assertion failure it prints a formatted diagnostic containing the filename, line, function, and failed condition, then aborts the process immediately.

## Dependencies
Depends on formatting and filesystem helpers to print the filename cleanly.

## Integration points
This function backs `ASSERT` and, in debug builds, `DEBUG_ASSERT` from `assertions.hpp`. Any assertion failure anywhere in the project funnels through this implementation.

## Risks
Assertions are intentionally fatal in release builds too, so misuse of `ASSERT` for recoverable conditions would create hard process termination in production.

## Test/build signals
The centralized implementation and simple behavior make it easy to reason about diagnostics. Presence of an always-on assertion path is a signal that internal invariants are treated seriously in runtime code.
