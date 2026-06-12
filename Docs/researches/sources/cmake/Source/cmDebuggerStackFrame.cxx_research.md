# Research: sources/cmake/Source/cmDebuggerStackFrame.cxx

## Purpose
Implements the debugger's stack-frame object for one active CMake listfile function call. It wraps source location, argument list, makefile pointer, and a generated frame id.

## Important APIs/Data Structures
Key elements are the static atomic `NextId`, the constructor, `GetLine`, and `GetArguments`. The stored `cmListFileFunction` reference is the authoritative source for line and argument metadata.

## Control Flow
Construction assigns a unique frame id via `fetch_add`, stores the source path and makefile pointer, and binds to the parsed function object. Query methods simply project line and arguments back out of that function metadata.

## Dependencies
Depends on `cmListFileCache` for `cmListFileFunction` and `cmListFileArgument`, plus `cmMakefile` through the header. There is no direct DAP dependency here.

## Integration Points
`cmDebuggerThread` owns these frames, and the adapter pushes/pops them around file parse and function call events. Stack-trace and variable-scope responses are built from the stored frame data.

## Risks
The frame stores the function by reference, so lifetime of the underlying `cmListFileFunction` object must outlive debugger inspection. The atomic id generator is process-global, which is fine for uniqueness but means ids are not deterministic across runs.

## Test/Build Signals
Behavior is simple enough for unit-style tests around id allocation and metadata access. Most practical validation occurs through stack-trace requests in debugger integration tests.
