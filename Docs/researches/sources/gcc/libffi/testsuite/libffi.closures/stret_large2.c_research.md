# Research: sources/gcc/libffi/testsuite/libffi.closures/stret_large2.c

## Purpose
Checks structure-return handling for a 116-byte struct, using four by-value aggregate parameters and comparing direct `ffi_call` against closure dispatch for a return type composed of fourteen `double` fields plus one `int`.

## Important APIs/Data Structures
- `struct_*byte`: oversized aggregate selected to cross ABI thresholds where some targets stop returning or passing structs in preferred registers.
- The native `cls_struct_*_fn` helper: sums matching fields from four incoming structs into a returned aggregate.
- The `cls_struct_*_gn` closure shim: copies the incoming structs out of `args` and stores the returned aggregate in `resp`.
- `ffi_type` element arrays: explicitly list every field so libffi must honor the exact aggregate layout.

## Control Flow
1. Describe the aggregate with one `ffi_type` per field and build a CIF that takes four copies of that struct and returns the same struct type.
2. Invoke the native helper with `ffi_call`, print the summed aggregate, and print a second `res:` line from the returned object.
3. Prepare the closure for the same CIF and re-run the test through generated code, expecting the same printed totals and checks.

## Dependencies
- Depends on `ffitest.h` and libffi closure support.
- Targets backend logic for large aggregate passing/return, especially ABIs that split work across general-purpose and floating-point registers.
- Uses explicit field-by-field descriptors instead of opaque blobs, so layout classification bugs surface clearly.

## Integration Points
- These files are classic structure-return stress tests for Darwin/AIX/PPC64-style ABI boundaries.
- They cover both caller-side and closure-side aggregate lowering with the same CIF.
- The size variants let the testsuite catch threshold-specific regressions rather than only obviously broken aggregate support.

## Risks
- Large aggregate return rules are highly target-specific; a backend can fail only at certain size or register-count boundaries.
- The source duplicates field descriptors manually, so descriptor order must stay synchronized with the struct definition.
- The mixed integer tail in some variants is intentional because it changes register-class decisions compared with an all-double aggregate.

## Test/Build Signals
- Contains DejaGNU directive `dg-output "22 15 17 25 6 13 19 18 22 15 17 25 6 26 16" `.
- Contains DejaGNU directive `dg-output "\nres: 22 15 17 25 6 13 19 18 22 15 17 25 6 26 16" `.
- Contains DejaGNU directive `dg-output "\n22 15 17 25 6 13 19 18 22 15 17 25 6 26 16" `.
- Contains DejaGNU directive `dg-output "\nres: 22 15 17 25 6 13 19 18 22 15 17 25 6 26 16" `.
- Includes: `ffitest.h`.
