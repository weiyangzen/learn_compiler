# Research: sources/cmake/Source/cmUVProcessChain.h

## Purpose
Declares the libuv-backed process pipeline builder and runtime object used to spawn one or more connected subprocesses.

## Important APIs/Data Structures
`cmUVProcessChainBuilder` exposes fluent configuration for commands, loop ownership, stdio routing, working directory, environment, and detached mode. `cmUVProcessChain` exposes lifecycle and inspection APIs such as `Valid`, `Wait`, `GetStatus`, `Finished`, `Terminate`, `OutputStream`, and `ErrorStream`. The nested `Status` struct and `ExceptionCode` enum define the child-process status model.

## Control Flow
The header encodes a builder-to-runtime flow: configure builder state, call `Start()`, then inspect or wait on the resulting chain. The runtime object is move-only, reflecting ownership of the internal libuv resources.

## Dependencies
Includes standard containers, `<cstdio>`, libuv, and forward declares the internal data type behind a `std::unique_ptr`.

## Integration Points
Consumers use this header to set up pipelines while keeping the implementation details of pipe creation, loop management, and exception decoding hidden in the `.cxx` file.

## Risks
The API exposes streams only for builtin output/error capture, and even comments note missing stdin support. Move-only semantics are correct for ownership but require callers to avoid accidental copies in container or callback code.

## Test/Build Signals
The builder API is the primary compile-time contract. Runtime tests should focus on state transitions promised by this interface, especially `Wait`, `Finished`, and status retrieval across multiple child processes.
