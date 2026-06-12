# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/debug-4.c

## Purpose
- Builds on the previous debug tests by introducing actual vector arithmetic and boolean operations before storing results in globals.
- This gives a debugger richer intermediate states than the pure copy path in `debug-3.c`.

## Important APIs and Data Structures
- Arithmetic setters use `vec_add` for unsigned, signed, and floating vectors, while boolean setters use `vec_cmpgt` followed by `vec_xor`.
- All common vector kinds are still represented as globals and local literals in `main()`.

## Control Flow
- Each setter transforms its input pointer value rather than simply copying it.
- `main()` prepares literal locals, invokes each setter, and returns, making the program a compact source of post-operation vector states for debug inspection.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- The file integrates with VMX intrinsic lowering and debug metadata for expression results, not just raw object storage.
- Together with `debug-3.c`, it separates plain copy visibility from computed-value visibility.

## Risks
- There is no runtime oracle for the arithmetic results, so semantic vector bugs would only show up if debug consumers or external checks inspect the state.
- Boolean computations depend on other globals such as `s8`, `s16`, and `s32`, so debugging assumptions must account for those global states.

## Test and Build Signals
- The file is expected to run silently; its real output is richer debug-visible computation state.
