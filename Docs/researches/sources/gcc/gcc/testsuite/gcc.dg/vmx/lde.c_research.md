# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/lde.c

## Purpose
- Tests `vec_lde`, the indexed element-load form, across byte, short, int, and float vector families.
- The emphasis is on lane placement from nonzero byte offsets rather than full aligned block loads.

## Important APIs and Data Structures
- Aligned scalar arrays `svuc`, `svsc`, `svus`, `svss`, `svui`, `svsi`, and `svf` provide data.
- The important APIs are `vec_lde`, `vec_extract`, and `check()`.

## Control Flow
- `init()` fills the source arrays with predictable values, then `test()` loads vectors using type-appropriate byte offsets such as `9*1`, `7*2`, or `3*4`.
- Each result is validated by extracting the lane that should contain the requested element and comparing it to the expected scalar.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This integrates with the element-load variant of the VMX load builtins and with scalar extraction from the resulting vectors.
- It complements `ld.c`, which checks aligned full-vector loads, and `ldl.c`, which checks left-load forms.

## Risks
- Only one offset per type family is covered.
- The test validates the chosen lane content rather than the entire loaded vector image.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Seven explicit scalar checks make offset-specific failures visible.
