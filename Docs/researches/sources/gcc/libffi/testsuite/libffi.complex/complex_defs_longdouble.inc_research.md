# Research: sources/gcc/libffi/testsuite/libffi.complex/complex_defs_longdouble.inc

## Purpose
Provides the macro binding that instantiates the shared complex-number test bodies for `long double` values by defining the libffi complex type descriptor, the C base type, and the formatting conversion helper.

## Important APIs/Data Structures
- `T_FFI_TYPE`: bound to `ffi_type_complex_longdouble`.
- `T_C_TYPE`: bound to `long double`, so shared `.inc` files compile as `_Complex `long double`` tests.
- `T_CONV`: formatting helper used in shared `printf` calls; here it applies no extra print conversion macro body beyond the empty `T_CONV` marker.

## Control Flow
1. Define the three macros needed by the shared `.inc` test bodies.
2. Rely on the including wrapper file to pull in one shared implementation after these macros are set.
3. Let the preprocessor instantiate a concrete precision-specific test without duplicating the logic.

## Dependencies
- Consumed by wrapper translation units such as `complex_double.c` or `cls_complex_float.c`.
- Assumes libffi exports the named complex `ffi_type` descriptor for the target build.
- Has no standalone executable logic; it is purely a configuration fragment.

## Integration Points
- Centralizes precision-specific choices for the whole `libffi.complex` testsuite subset.
- Keeps the shared `.inc` files precision-agnostic while still producing concrete test binaries.
- Any change here affects every wrapper that includes the file.

## Risks
- A wrong macro binding silently changes the meaning of every including test file.
- The float variant needs `T_CONV` because `printf` promotes `float` to `double`; omitting that would make diagnostics misleading.
- If a target build lacks the expected libffi complex descriptor, wrappers that depend on this file will fail to compile.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
