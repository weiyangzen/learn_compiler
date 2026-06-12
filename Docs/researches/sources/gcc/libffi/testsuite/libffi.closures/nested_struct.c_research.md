# Research: sources/gcc/libffi/testsuite/libffi.closures/nested_struct.c

## Purpose
Checks that libffi can pass and return nested structs by value when one aggregate contains two different 16-byte structs and is itself passed as an argument and returned as a result.

## Important APIs/Data Structures
- `cls_struct_16byte1`, `cls_struct_16byte2`, `cls_struct_combined`: nested aggregates used to model mixed scalar layouts inside a parent return type.
- `cls_struct_combined_fn`: combines fields from two leaf structs and one nested struct to produce a deterministic aggregate result.
- `cls_struct_combined_gn`: closure adapter that copies three struct-by-value arguments out of `args` and stores the returned aggregate in `resp`.
- `ffi_type` descriptors for all three structs: nested `elements` arrays encode the by-value ABI layout that libffi must honor.

## Control Flow
1. Construct `ffi_type` metadata for the two leaf structs and the enclosing combined struct.
2. Prepare a CIF that takes three struct-by-value arguments and returns `cls_struct_combined`, then execute `ffi_call` against the native function.
3. Prepare a closure with the same CIF and invoke the generated entry point, expecting identical arithmetic and identical printed output.

## Dependencies
- Depends on `ffitest.h` and the generic libffi test utilities.
- Relies on nested `ffi_type` composition, not just flat scalar descriptors.
- Uses `CHECK_DOUBLE_EQ` and `CHECK_FLOAT_EQ` to catch both packing issues and numeric corruption.

## Integration Points
- Exercises the same nested aggregate description in both `ffi_call` and closure mode.
- Models a common compiler ABI case where small structs are flattened differently than plain scalar parameter lists.
- Provides a readable regression target for backend changes in small-aggregate classification.

## Risks
- If backend code flattens nested structs differently between caller and callee paths, the test will still compile but return wrong field sums.
- The test assumes the nested `ffi_type` objects remain valid for the whole call and closure setup sequence.
- Differences in leaf-struct size/alignment rules are architecture-sensitive, so this kind of test frequently exposes backend-specific ABI regressions.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "9 2 6 1 2 3 4 5 6 3 1 8: 15 10 13 10 12 13" `.
- Contains DejaGNU directive `dg-output "\n9 2 6 1 2 3 4 5 6 3 1 8: 15 10 13 10 12 13" `.
- Includes: `ffitest.h`.
