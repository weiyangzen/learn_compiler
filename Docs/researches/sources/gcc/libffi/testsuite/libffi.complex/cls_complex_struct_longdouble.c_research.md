# Research: sources/gcc/libffi/testsuite/libffi.complex/cls_complex_struct_longdouble.c

## Purpose
Thin wrapper translation unit that instantiates the shared test body from `cls_complex_struct.inc` for the long double complex variant by first binding the type macros from `complex_defs_longdouble.inc`.

## Important APIs/Data Structures
- `#include `complex_defs_longdouble.inc``: selects the concrete `ffi_type_complex_*` descriptor, base C type, and formatting conversion macro.
- `#include `cls_complex_struct.inc``: injects the real helper function(s), `main`, and assertions for this variant.
- No local functions are declared; the entire executable logic comes from the included fragments.

## Control Flow
1. Include the precision-binding macro file.
2. Include the shared `.inc` implementation so the preprocessor emits a concrete standalone test translation unit.
3. Compile and run the instantiated test under DejaGNU as a normal executable.

## Dependencies
- Depends directly on `complex_defs_longdouble.inc` and `cls_complex_struct.inc`.
- Indirectly depends on `ffitest.h`, `<complex.h>`, and libffi through the shared body.
- Uses the preprocessor as the code-sharing mechanism across complex precisions.

## Integration Points
- Keeps per-precision test binaries separate while avoiding code duplication in the complex testsuite.
- Lets one shared behavioral test cover `float complex`, `double complex`, and `long double complex` with minimal maintenance overhead.
- The wrapper itself is the unit that the testsuite compiles and executes.

## Risks
- Because the file contains only includes, build or runtime behavior changes entirely if either shared include changes.
- This wrapper is only as accurate as the long double complex mapping provided by `complex_defs_longdouble.inc`.
- If the shared body assumes properties that differ by precision, the wrapper is where those mismatches surface.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Includes: `complex_defs_longdouble.inc`, `cls_complex_struct.inc`.
