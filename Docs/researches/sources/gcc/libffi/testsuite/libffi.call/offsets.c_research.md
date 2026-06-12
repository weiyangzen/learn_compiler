# Research: sources/gcc/libffi/testsuite/libffi.call/offsets.c

## Purpose
Validates `ffi_get_struct_offsets` against the compiler's actual layout for a simple mixed struct. This covers the introspection API rather than call dispatch.

## Important APIs/Data Structures
- `struct test_1 { char c; float f; char c2; int i; }`.
- Synthetic `ffi_type test_1_type` with `elements` array.
- `size_t test_1_offsets[4]` receives libffi-computed field offsets.

## Control Flow
- Builds a libffi struct descriptor matching `struct test_1`.
- Calls `ffi_get_struct_offsets(FFI_DEFAULT_ABI, &test_1_type, test_1_offsets)`.
- Checks the returned status, total size, and every field offset against `offsetof`.

## Dependencies
- `ffitest.h` and `<stddef.h>`.
- libffi support for struct offset computation.

## Integration Points
- Complements the many struct call tests by checking the layout API directly.
- Useful for consumers that build marshaling layers from libffi's struct metadata.

## Risks
- It covers only one struct shape.
- ABI-specific padding is the whole point of the test, so failures are often target-specific rather than universally reproducible.

## Test/Build Signals
- Strong oracle: direct comparison to `sizeof` and `offsetof`.
- A passing run proves both libffi's struct-size computation and per-field offset reporting for this layout.
