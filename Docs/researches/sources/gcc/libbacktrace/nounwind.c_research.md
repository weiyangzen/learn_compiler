# Research: sources/gcc/libbacktrace/nounwind.c

## Purpose
Supplies stub implementations of stack-walking entry points when the unwind library is unavailable. This keeps libbacktrace linkable while clearly reporting that stack traces cannot be produced.

## Important APIs and Data Structures
- `backtrace_full` and `backtrace_simple` are the only exported functions in this file.
- Both accept the normal libbacktrace callback signatures but never invoke the frame callbacks.

## Control Flow
Each function immediately calls the provided error callback with a fixed diagnostic and returns `0`. There is no state mutation and no attempt to inspect the program stack.

## Dependencies
Relies only on libbacktrace type definitions from `backtrace.h` and `internal.h`.

## Integration Points
This file is a build-time fallback alternative to unwind-backed implementations such as `simple.c` and any full-stack unwinder used elsewhere in the library. Callers above the API boundary receive a consistent failure mode without needing conditional compilation.

## Risks
Callers that interpret a `0` return as success without honoring the error callback would silently lose traces. Feature detection therefore has to respect the compile-time unwind configuration.

## Test/Build Signals
There is no dedicated test here; its main signal is successful compilation on targets lacking unwind support. Downstream tests guarded by `BACKTRACE_SUPPORTED` avoid relying on stack traces in this configuration.
