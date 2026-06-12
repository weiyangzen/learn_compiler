# Research: sources/gcc/libffi/testsuite/libffi.call/callback4.c

## Purpose
Final callback/struct layout variant in this cluster. It tests an outer byte, an array of nested `{ double, unsigned char }` records, and a trailing byte, returning the modified struct after invoking a callback.

## Important APIs/Data Structures
- `test_structure_12` contains `c1`, `s[2]` where each element is `{ double d; unsigned char c; }`, and `c2`.
- `ts12a_type` models one record, `ts12b_type` models two records, and `ts12_type` models the full aggregate.
- Callback increments global `i`.

## Control Flow
- Builds nested libffi struct descriptors matching the source layout.
- Prepares a two-argument CIF: struct by value plus function pointer, with struct return.
- Initializes all fields, invokes `ffi_call`, then checks every nested field, both outer bytes, callback side effect, and total struct size.

## Dependencies
- Shared libffi test harness and allocator usage.

## Integration Points
- Broadens the callback family to cover arrays of nested structs rather than arrays of scalars or a single nested struct.
- Still uses ordinary C callback pointers passed through `ffi_call`, not libffi closures.

## Risks
- This is the most layout-dense member of the four-file family and is likely to expose bugs in nested aggregate flattening.
- The synthetic “array as struct-of-two-elements” mapping must stay consistent with the compiler's actual packing.

## Test/Build Signals
- Size equality and per-field assertions provide both layout and semantic validation.
- The printed trace makes field-order corruption visible without a debugger.
