# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ops-long-2.c

## Purpose
- Negative overload test for VMX store builtins that should not accept `long *` or `unsigned long *` bases in released `<altivec.h>` interfaces.
- Its job is to pin the rejection boundary so future header changes do not accidentally widen unsupported parameter combinations.

## Important APIs and Data Structures
- The file covers store builtins `vec_st`, `vec_ste`, `vec_stl`, `vec_stvewx`, `vec_stvx`, and `vec_stvxl`.
- Each call is annotated with a `dg-error "invalid parameter combination"` expectation.

## Control Flow
- Functions `f36` and `f37` enumerate the unsupported store forms against `var_long_ptr` and `var_unsigned_long_ptr`.
- There is no branching or runtime path; the important control flow is the testsuite's expectation that each invalid call triggers a front-end diagnostic.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.
- Uses `<stdlib.h>` for `abort()` or other runtime support.

## Integration Points
- This integrates with header overload resolution and compile-time diagnostics for rejected builtin signatures.
- It is the rejection-side companion to `ops-long-1.c`, which lists the neighboring long-pointer forms that remain supported.

## Risks
- If the diagnostic wording changes materially, the test may need updates even if the semantic rejection remains correct.
- The source only covers the long-pointer rejection boundary, not all invalid builtin combinations.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The pass condition is emission of the annotated `invalid parameter combination` errors, not successful code generation.
- GCC testsuite directives mark this translation unit as a compile-only regression.
- Annotated `dg-error` expectations define the pass condition for invalid builtin combinations.
