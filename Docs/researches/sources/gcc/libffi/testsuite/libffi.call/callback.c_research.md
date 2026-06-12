# Research: sources/gcc/libffi/testsuite/libffi.call/callback.c

## Purpose
Exercises passing a struct-by-value plus a callback pointer through `ffi_call`, with a returned struct result. It checks that libffi can describe nested arrays inside a struct and preserve callback invocation side effects.

## Important APIs/Data Structures
- `test_structure_12` contains `unsigned char`, `double s[2]`, and another `unsigned char`.
- `callback()` increments global `i`.
- Local `ffi_type` graph models the array field as a nested struct of two doubles, then embeds that inside the outer struct type.

## Control Flow
- Builds nested `ffi_type` descriptors for the array-like substructure and outer struct.
- Prepares a CIF taking the struct and a function pointer, returning the same struct.
- Initializes the input struct, calls `ffi_call`, prints before/after values, and checks each field plus the callback side effect.

## Dependencies
- `ffitest.h` and libffi's struct type facilities.
- Heap allocation for an aligned result buffer.

## Integration Points
- One of four structurally similar callback+struct tests that vary nesting/layout.
- Uses `ffi_type_pointer` for the callback parameter rather than closure APIs; the callback itself is a normal C function pointer passed through libffi.

## Risks
- libffi does not natively model C arrays, so the test relies on representing the array as a nested struct of repeated element types.
- Exact equality checks on the incremented doubles assume straightforward arithmetic.

## Test/Build Signals
- `CHECK(ts12_type.size == sizeof(test_structure_12))` validates libffi's computed layout against the compiler's layout.
- The printed before/after trace helps diagnose whether the failure is in struct passing, return marshalling, or callback invocation.
