# Research: sources/gcc/libffi/testsuite/libffi.call/callback2.c

## Purpose
Variant of the callback/struct test where the outer struct contains a nested single-field struct, a two-double sequence, and a trailing byte. It broadens coverage of nested-struct layout plus callback-pointer passing.

## Important APIs/Data Structures
- `test_structure_12` contains `struct { double d; } s1`, `double s[2]`, and `unsigned char c2`.
- `ts12a_type`, `ts12b_type`, and `ts12_type` model the nested layout.
- Global `i` is incremented by `callback()`.

## Control Flow
- Constructs three libffi struct descriptors: one for `s1`, one for the two-double sequence, and one for the outer aggregate.
- Prepares a CIF returning the outer struct.
- Calls `struct12` through `ffi_call`, then checks the mutated nested field, array elements, trailing byte, callback side effect, and computed struct size.

## Dependencies
- Shared `ffitest.h` macros and libffi struct APIs.
- Dynamic allocation for the returned struct.

## Integration Points
- Sits in a family with `callback.c`, `callback3.c`, and `callback4.c`, each probing a different nesting/order pattern.
- Validates that libffi's synthetic struct descriptions match compiler layout for nested structs.

## Risks
- As with the sibling tests, array modeling is approximate and depends on translating the array into a nested struct descriptor.
- Layout bugs can appear only on certain ABIs, making failures target-specific.

## Test/Build Signals
- `CHECK(ts12_type.size == sizeof(test_structure_12))` is the explicit layout signal.
- The test prints input and output fields, which helps distinguish argument corruption from return corruption.
