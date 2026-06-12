# Research: sources/ccache/src/ccache/signalhandler.hpp
## Purpose
Declares the signal-handling abstraction used to coordinate compiler subprocess cleanup and temporary-file cleanup on POSIX systems.

## Important APIs/Data Structures
- `SignalHandler(Context&)`, `~SignalHandler()`
- Static helpers `on_signal`, `block_signals`, `unblock_signals`, `get_handled_signals`
- RAII helper `SignalHandlerBlocker`
- Windows builds get inline no-op implementations.

## Control Flow
- The interface separates installation/lifecycle from temporary masking via the blocker type.

## Dependencies
- Depends on `Context` forward declaration and `std::vector<int>`.

## Integration Points
- Used by process execution and likely top-level compile orchestration.

## Risks
- The Windows no-op definitions mean callers must not assume signal semantics exist cross-platform.

## Test/Build Signals
- Conditional inline Windows implementations keep cross-platform builds compiling without needing a separate `.cpp` path.
