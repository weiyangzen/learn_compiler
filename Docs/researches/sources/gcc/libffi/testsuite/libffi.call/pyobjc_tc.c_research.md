# Research: sources/gcc/libffi/testsuite/libffi.call/pyobjc_tc.c

## Purpose
Duplicate PyObjC-oriented struct marshalling test that validates nested `Point`/`Size`/`Rect` argument passing with a string and integer context, returning a simple integer status.

## Important APIs/Data Structures
- Runtime-built `ffi_type` descriptors for `Point`, `Size`, and `Rect`.
- Target `doit(int, char*, Point, Rect, int) -> int`.
- Arrays `arglist[6]` and `values[6]`.

## Control Flow
- Creates libffi struct descriptors, prepares a five-argument CIF, initializes scalar and struct values, prints the outgoing call summary, then calls `doit` via `ffi_call`.
- Prints the returned integer afterward.

## Dependencies
- `ffitest.h`.
- Dynamic allocation for the struct-element arrays.

## Integration Points
- Functionally the same as `pyobjc-tc.c`; the two files likely exist to satisfy historical naming patterns in different test harnesses.
- Covers a binding-style use case where nested structs are passed by value into a foreign method call.

## Risks
- Same memory-leak-at-exit caveat as `pyobjc-tc.c`.
- Duplication means future maintenance can drift if only one copy is updated.

## Test/Build Signals
- Success is observable through the matching printed call trace and the final `The result is 42`.
- The lack of explicit `CHECK` on the trace means it is primarily a runtime smoke/regression test.
