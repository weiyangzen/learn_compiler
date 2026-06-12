# Research: sources/gcc/gcc/m2/gm2-gcc/m2top.h

## Purpose
`m2top.h` declares the small C/C++ API for top-level gm2 context handling and the `flag_unit_at_a_time` toggle.

## Important APIs/data structures
- Declares:
  - `m2top_StartGlobalContext`
  - `m2top_EndGlobalContext`
  - `m2top_SetFlagUnitAtATime`
- Uses standard gm2 `EXTERN` linkage macros.

## Control flow
- No runtime logic lives in the header.
- It defines the C/C++ entry points that wrap top-level compiler context behavior.

## Dependencies
- Requires `bool` visibility from prior GCC or system includes.
- Depends on `m2top.cc` implementation.

## Integration points
- Used by gm2-gcc components that need the top-level shim from C/C++.
- Mirrors the `.def` module almost exactly.

## Risks
- The narrow API hides that the implementation is mostly empty, which can encourage overreliance.

## Test/build signals
- Build signal is successful inclusion and linkage.
- Runtime signal is primarily through the unit-at-a-time flag setter.
