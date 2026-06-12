# Research: sources/gcc/libffi/testsuite/libffi.call/align_mixed.c

## Purpose
Regression test for argument alignment in a mixed integer/double signature. It verifies that `ffi_call` preserves ABI-required placement when scalars alternate between integer and floating-point classes.

## Important APIs/Data Structures
- Test function `align_arguments(int, double, int, double)` returns a `float`.
- libffi state: `ffi_cif`, argument type array, values array.
- Uses `ABI_NUM`/`ABI_ATTR` from `ffitest.h` so the same source can target alternate ABIs.

## Control Flow
- Builds a four-argument CIF with `sint, double, sint, double` and `float` return type.
- Computes the expected result by calling `align_arguments` directly.
- Calls the same function through `ffi_call` and compares the returned float.

## Dependencies
- `ffitest.h` for `CHECK`, `ABI_NUM`, and the standard libffi includes.
- Core libffi APIs `ffi_prep_cif` and `ffi_call`.

## Integration Points
- Runs inside the DejaGnu `libffi.call` suite as a simple `main`-based executable.
- Shares the same alignment-sensitive theme as `align_stdcall.c` and `bpo_38748.c`.

## Risks
- The equality check uses exact float comparison, so it assumes no arithmetic divergence between the direct and ffi-mediated path.
- Any ABI bug in mixed register/stack classification should surface here quickly.

## Test/Build Signals
- Emits `align arguments tests ok!` on success.
- `dg-do run` marks it as a runtime regression rather than compile-only coverage.
