# Research: sources/cmake/Source/cmUVProcessChain.cxx

## Purpose
Implements multi-process pipeline execution on top of libuv, including stdio wiring, optional built-in capture streams, timeout waiting, and platform-specific exception reporting.

## Important APIs/Data Structures
Defines `cmUVProcessChain::InternalData`, with per-stream `StreamData` and per-child `ProcessData`, and implements the `cmUVProcessChainBuilder` fluent setters plus `Start()`. Runtime status is represented by `cmUVProcessChain::Status`, which records spawn result, completion flag, exit status, and termination signal.

## Control Flow
`Start()` constructs a chain, calls `Prepare()` to select a loop and set up stdio pipes, then `SpawnProcess()` for each configured command and finalizes via `Finish()`. `Prepare()` creates built-in capture pipes or inherits external file descriptors, and allocates inter-process pipes between adjacent commands. `Wait()` optionally starts a timer and repeatedly runs the loop until all children complete or the timeout fires. `Status::GetException()` interprets spawn failures and maps Windows status codes or POSIX signals into higher-level exception categories.

## Dependencies
Depends on libuv, `cmUVHandlePtr`, `cmGetPipes`, `cmsys/Process` for kill-by-pid, and `cm_fileno.hxx` for `FILE*` to fd conversion. It also uses standard signal/status headers and conditional Windows constants.

## Integration Points
This is CMake's reusable subprocess-pipeline engine for components that need process chaining with libuv-based IO capture rather than the older synchronous process APIs. The paired stream wrappers can consume the built-in output and error pipes.

## Risks
Input builtin-stream support is explicitly marked `FIXME`, so stdin handling is incomplete by design. Process completion accounting increments even on spawn failure, which is intentional but easy to misread. Termination is a separate manual step after leaving the event loop, so misuse can leave child processes running.

## Test/Build Signals
Important signals include correct pipe setup for first/middle/last processes, merged stderr/stdout behavior, timeout handling through the libuv timer, and exception classification on both Windows and POSIX. Version-gated libuv flags also make cross-version build coverage important.
