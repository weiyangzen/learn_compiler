# Research: sources/gcc/libbacktrace/unittest.c

## Purpose
Adds a focused regression test for `backtrace_vector_release`, specifically the case where the vector's logical size is zero but spare capacity remains.

## Important APIs and Data Structures
- `count` tracks whether the error callback fired.
- `error_callback` increments `count` instead of printing.
- `test1` constructs a `backtrace_vector`, grows it, rewrites its accounting fields, and calls `backtrace_vector_release`.

## Control Flow
The test grows a vector by 100 bytes, then manually converts the post-growth state into a zero-sized vector with all space counted as available capacity. It then releases the vector and expects success, no callback invocations, and a `NULL` base pointer. Any deviation increments the shared `failures` counter.

## Dependencies
Depends on `internal.h` for `struct backtrace_vector` and on allocator/vector helpers from `mmap.c`.

## Integration Points
This directly protects the vector lifecycle used heavily by object parsers like XCOFF. It also implicitly validates that `backtrace_free` tolerates aligned partial frees from the vector helper layer.

## Risks
Because the test edits vector bookkeeping fields manually, it encodes an internal invariant rather than public behavior. If vector semantics change, the test may need synchronized updates.

## Test/Build Signals
Prints a single PASS/FAIL line for the zero-size release scenario. Successful execution indicates the vector release path does not report spurious errors when releasing all spare capacity.
