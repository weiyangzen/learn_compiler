# Research: sources/cmake/Source/cmWorkingDirectory.h

## Purpose
Declares a non-copyable RAII wrapper for temporarily changing the working directory.

## Important APIs/Data Structures
- Constructor `cmWorkingDirectory(std::string const& newdir)` and destructor encode the scope-based behavior.
- `SetDirectory`, `Pop`, `Failed`, `GetError`, and `GetOldDirectory` form the operational API.
- Internal state is just `OldDir` and `Error`.

## Control Flow
The public interface makes directory restoration explicit through `Pop()` but also guarantees automatic cleanup in the destructor. Error reporting is passive: callers query `Failed()` or `GetError()` after an operation rather than receiving exceptions.

## Dependencies
- `std::string` and `cmConfigure.h`.

## Integration Points
The class is a small utility intended for use wherever a scoped directory change is easier to reason about than paired manual calls into `cmSystemTools`.

## Risks
Because the type is process-global in effect but object-local in shape, incorrect concurrent use would still race on the real working directory. Error state is mutable and shared across calls, so callers should read it soon after a failing operation.

## Test/Build Signals
Compile-time surface is minimal. Runtime tests should focus on restoration behavior and on observable error strings after failed directory changes.
