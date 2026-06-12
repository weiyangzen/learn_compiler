# Research: sources/gcc/libffi/testsuite/libffi.closures/nested_struct11.c

## Purpose
Exercises the homogeneous floating-point aggregate path described by the AArch64 procedure call standard by passing and returning a nested struct composed only of float pairs, surrounded by integer arguments.

## Important APIs/Data Structures
- `A`, `B`, `C`: `C` nests two two-float structs, producing an HFA-like aggregate that some ABIs classify specially.
- `C_fn`: copies the nested float members through unchanged while also checking the surrounding integer arguments.
- `ffi_type` descriptors for the nested float structs: these are the key ABI contract for the call.

## Control Flow
1. Build `ffi_type` descriptors for `A`, `B`, and `C`, then assemble a seven-argument CIF with six `int32` values around the nested float aggregate.
2. Call `C_fn` through `ffi_call` and verify both the integer arguments and the copied nested floats.
3. Exit after the direct-call path; this file intentionally focuses on `ffi_call` rather than closures.

## Dependencies
- Depends on `ffitest.h` for float-aware checks.
- Relies on backend support for special-case HFA or similar float-aggregate classification rules.
- Uses nested struct descriptors rather than a flat four-float struct, which is the point of the regression.

## Integration Points
- Acts as an ABI conformance test for targets, especially AArch64, where homogeneous float aggregates may bypass generic aggregate passing rules.
- Shows that scalar arguments before and after the nested aggregate do not disturb its classification.
- Complements the closure-heavy nested tests with a pure caller-side ABI scenario.

## Risks
- Backends that treat nested HFAs as ordinary structs instead of special floating-point aggregates can misplace the entire `source` object.
- Because the function returns the same aggregate shape it receives, both incoming and outgoing HFA logic must agree.
- The file documents an architecture-specific intent, so failures may only surface on ABIs with HFA rules.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "1, 1, 1, 1, 1, 1\n" `.
- Contains DejaGNU directive `dg-output "1.0, 2.0, 4.0, 8.0, 1.0, 2.0, 4.0, 8.0" `.
- Includes: `ffitest.h`.
