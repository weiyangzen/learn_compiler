# Research: sources/cmake/Source/CPack/cmCPackLog.h

## Purpose
This header declares the CPack logging facility and the macros/helpers that generators use for tagged, file/line-aware diagnostics.

## Important APIs/Data Structures
- `cmCPack_Log` is a generic macro that formats a stream expression and forwards it to a logger instance.
- `cmCPackLog` exposes overloaded `Log(...)` entry points plus verbosity/debug/quiet controls and configurable prefixes/streams.
- `cm_log_tags` defines the tag bitmask used throughout CPack: `LOG_OUTPUT`, `LOG_VERBOSE`, `LOG_DEBUG`, `LOG_WARNING`, and `LOG_ERROR`.
- `cmCPackLogWrite` is a small wrapper for length-preserving writes through stream insertion.
- Private state stores mode flags, prefix strings, default console streams, optional log stream/file ownership, newline tracking, and the last tag.

## Control Flow
- The overload set funnels all logging calls into the length-aware `Log(int tag, ..., size_t length)` implementation in the `.cxx`.
- Prefix configuration and stream setters allow the same logger to serve both interactive console output and persistent log capture.
- The header-level convenience methods are intended to make verbosity/debug/quiet toggles cheap for callers.

## Dependencies
- Includes `<ostream>`, `<memory>`, and `<string>` because the logger owns or references output streams directly.
- Uses `strlen` from `<cstring>` in the convenience overloads.

## Integration Points
- CPack generators and the generator factory rely on this type directly.
- The macro-based interface means most call sites do not build strings themselves; they pass stream expressions that become file/line-aware messages here.

## Risks
- `VerboseOff`, `DebugOff`, and `QuietOff` all call `Set... (true)` instead of `false`, which is an API-level bug visible directly in the header.
- The logger API assumes the `msg` pointer is non-null for overloads using `strlen`, so bad call sites would fail hard before reaching implementation checks.
- Macro-based logging hides control flow and can dereference a null logger if callers fail to initialize one.

## Test/Build Signals
- The header gives clear unit-test targets: tag filtering, convenience toggles, prefix application, and `cmCPackLogWrite` length-preserving output.
- Compile-time regressions here would have broad blast radius because macros and overloads are used across most CPack generator code.
