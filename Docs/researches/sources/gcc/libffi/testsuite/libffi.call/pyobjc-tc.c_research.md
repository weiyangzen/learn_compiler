# Research: sources/gcc/libffi/testsuite/libffi.call/pyobjc-tc.c

## Purpose
Struct marshalling test derived from PyObjC use cases. It checks that libffi can pass a nested `Point` plus `Rect` aggregate alongside ordinary scalar arguments.

## Important APIs/Data Structures
- Structs `Point`, `Size`, and `Rect`.
- Target `doit(int, char*, Point, Rect, int) -> int`.
- Dynamic `ffi_type` descriptors for `point_type`, `size_type`, and `rect_type`.

## Control Flow
- Allocates and populates the struct descriptors at runtime.
- Prepares a five-argument CIF returning `sint`.
- Initializes sample values, prints the outgoing call, invokes `doit` through `ffi_call`, and prints the integer result.

## Dependencies
- `ffitest.h` and heap allocation for `elements` arrays.
- libffi struct support.

## Integration Points
- Originates from a real Objective-C bridge consumer.
- Nearly identical to `pyobjc_tc.c`, likely maintained for naming compatibility or historical reasons in the harness.

## Risks
- The file does not free the dynamically allocated `elements` arrays before exit, which is acceptable for a short-lived test process but worth noting.
- It checks `ffi_prep_cif` status but does not assert the printed argument trace programmatically.

## Test/Build Signals
- The call-site and callee both print the struct contents, making mismatches easy to inspect.
- Returning `42` provides a minimal semantic confirmation that the call completed successfully.
