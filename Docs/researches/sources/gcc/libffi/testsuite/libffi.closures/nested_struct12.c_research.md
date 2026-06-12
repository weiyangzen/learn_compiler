# Research: sources/gcc/libffi/testsuite/libffi.closures/nested_struct12.c

## Purpose
Checks a nested float-struct call path using dynamically allocated `ffi_type` arrays, rather than fixed local descriptor arrays, to ensure libffi can call a function that receives a float plus a nested float aggregate and returns a float.

## Important APIs/Data Structures
- `stru_FF` and `stru_Nested_F`: nested float-only structs used to model a small aggregate argument.
- `testNestedFloatStruct`: sums `arg1`, the top-level float field, and the two nested float fields.
- `ffi_prep_cif` and dynamically allocated `ffi_type **` arrays: the test builds the aggregate description at runtime.

## Control Flow
1. Allocate descriptor arrays for the inner struct, the outer struct, the argument list, and the call values.
2. Describe the inner two-float struct first, then embed it inside the outer struct descriptor.
3. Prepare a two-argument CIF, call `testNestedFloatStruct`, validate the float sum, and free the descriptor arrays.

## Dependencies
- Depends on `ffitest.h` and libffi core call APIs.
- Uses heap allocation from the C runtime to build temporary descriptor arrays.
- Does not exercise closures; it is focused on runtime construction of nested aggregate metadata.

## Integration Points
- Covers code paths where bindings build libffi type graphs dynamically instead of declaring them statically.
- Validates that nested float aggregates can be described from raw `ffi_type **` arrays without special compiler assistance.
- Provides a small but realistic example for foreign-function layers that allocate descriptors on demand.

## Risks
- The file allocates `arg2` as a raw float buffer sized to `stru_Nested_F`, so the test assumes plain contiguous layout for the nested struct.
- Heap-allocated descriptor arrays must remain alive for the whole call; an early free would create hard-to-debug corruption.
- Because there is no closure path, this file only covers caller-side ABI handling.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Includes: `ffitest.h`.
- Uses `CHECK_FLOAT_EQ(ts12_result, 138.2f)` as the decisive correctness signal rather than `dg-output` text matching.
