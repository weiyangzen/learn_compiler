# Research: sources/gcc/libffi/testsuite/libffi.closures/nested_struct1.c

## Purpose
Extends the base nested-struct by-value test with a fourth struct argument, ensuring that libffi still returns the same nested aggregate correctly when another aggregate is present later in the parameter list.

## Important APIs/Data Structures
- `cls_struct_16byte1`, `cls_struct_16byte2`, `cls_struct_combined`: same nested aggregate family as `nested_struct.c`.
- `cls_struct_combined_fn`: receives four struct-by-value arguments but computes the result from the first three, making the fourth parameter a calling-convention stressor.
- `cls_struct_combined_gn`: closure entry point that copies four incoming structs before delegating to the native helper.

## Control Flow
1. Describe all three struct layouts with `ffi_type` arrays and build a four-argument CIF.
2. Run `ffi_call` against the native function and verify that the unused trailing struct argument does not disturb register/stack classification for the returned aggregate.
3. Prepare the equivalent closure and invoke it through generated code to ensure the closure path preserves the same argument ordering.

## Dependencies
- Depends on `ffitest.h` and nested `ffi_type` composition exactly like `nested_struct.c`.
- Uses both direct and closure invocation so it covers caller-side and callee-side aggregate marshaling.
- Its field layout combines `double`, `float`, and `int`, which tends to stress ABI register partitioning.

## Integration Points
- Acts as a follow-on regression for small aggregate argument ordering once an extra by-value struct is appended.
- Shares the same structure descriptors between direct-call and closure paths, so backend inconsistencies show up immediately.
- Complements `nested_struct.c` by confirming that later parameters do not retroactively alter return-value handling.

## Risks
- A backend bug can appear only when enough by-value struct parameters exhaust a preferred register class; this file is aimed at that transition point.
- The helper does not use `b3` in its arithmetic, so the main value of the test is ABI placement rather than algorithmic complexity.
- If a compiler reorders or pads the leaf structs unexpectedly for a target, both call paths can drift from the expected printed values.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "9 2 6 1 2 3 4 5 6 3 1 8 3 2 4: 15 10 13 10 12 13" `.
- Contains DejaGNU directive `dg-output "\n9 2 6 1 2 3 4 5 6 3 1 8 3 2 4: 15 10 13 10 12 13" `.
- Includes: `ffitest.h`.
