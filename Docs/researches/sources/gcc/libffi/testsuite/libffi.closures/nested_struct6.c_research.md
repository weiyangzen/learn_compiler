# Research: sources/gcc/libffi/testsuite/libffi.closures/nested_struct6.c

## Purpose
Tests by-value nested-struct marshaling for `nested_struct6.c` by combining a leaf struct ``double` + `unsigned char`` with a parent struct ``struct A` nested inside `B` with a trailing byte` and an additional ``C` carrying `long` plus `unsigned char`` argument, then validating that direct calls and closure calls compute the same aggregate result.

## Important APIs/Data Structures
- `A`, `B`, `C`: aggregate layouts chosen to stress ABI classification for nested by-value parameters and return values.
- `B_fn`: native helper that combines incoming fields into a returned `B`, making packing errors visible in both scalar and nested members.
- `B_gn`: closure trampoline that copies struct arguments out of `void **args` and writes the returned aggregate into `resp`.
- `ffi_prep_cif`, `ffi_call`, and `ffi_prep_closure_loc`: prepare the call interface and verify parity between direct and closure dispatch.

## Control Flow
1. Build `ffi_type` descriptors for each struct, nesting the child descriptors inside the parent `elements` arrays.
2. Execute the native helper via `ffi_call` and check the resulting aggregate fields against the arithmetic encoded in `B_fn`.
3. Install `B_gn` as a closure for the same CIF and invoke the generated code path, expecting identical output and checks.

## Dependencies
- Depends on `ffitest.h` for `CHECK`, `FFI_FN`, and test harness utilities.
- Relies on struct-by-value support in both caller and closure backends.
- Uses scalar `ffi_type_*` descriptors chosen to mirror the exact field order of the C structs.

## Integration Points
- Provides a focused ABI regression target for nested aggregate layout and small-struct returns.
- Covers both libffi caller logic and closure-generated callee logic with the same type description.
- The chosen field ordering is deliberate: it probes how the backend handles nested aggregates that mix different scalar classes.

## Risks
- Any mismatch between the declared `ffi_type` nesting and the real C layout would invalidate the test, so descriptor ordering is critical.
- Architectures with special rules for small structs may fail only when nested aggregates cross a register/stack boundary.
- Because the result is another struct, the test is sensitive to both incoming argument placement and outgoing return-value classification.
- The file documents regression context `PR 25630`, so changes to backend ABI lowering should be read against that historical failure mode.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "1 7 12 127 99 2 9: 15 242 143" `.
- Contains DejaGNU directive `dg-output "\n1 7 12 127 99 2 9: 15 242 143" `.
- Includes: `ffitest.h`.
