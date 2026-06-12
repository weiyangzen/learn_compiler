# Research: sources/gcc/gcc/m2/gm2-gcc/m2convert.h

## Purpose
`m2convert.h` is the C/C++ declaration surface for the gm2 conversion subsystem. It gives the rest of the front end access to conversion helpers implemented in `m2convert.cc`.

## Important APIs/data structures
- Core API: `m2convert_BuildConvert(location, type, value, checkOverflow)`.
- Specialized entry points:
  - `m2convert_ConvertToPtr`
  - `m2convert_ConvertString`
  - `m2convert_ConvertConstantAndCheck`
  - `m2convert_convertToPtr`
  - scalar family helpers `ToCardinal`, `ToInteger`, `ToWord`, `ToBitset`, `ToLoc`, `ToPIMByte`
  - `m2convert_GenericToType`
- Uses GCC `tree` and `location_t` as the only data types in the interface.
- The `EXTERN` macro pattern is the standard gm2 header convention for C linkage under both C and C++ compilation.

## Control flow
- No runtime control flow is defined here.
- The header organizes callers toward one of three usage patterns:
  1. general conversion with `BuildConvert`,
  2. semantic convenience conversions to canonical gm2 scalar types,
  3. special-case generic/system conversions.

## Dependencies
- Implicitly depends on GCC types being available before inclusion.
- Shares the common gm2 `EXTERN`/`extern "C"` pattern used throughout this directory.

## Integration points
- Included by implementation units such as `m2expr.cc`, `m2decl.cc`, and other gm2 front-end files that need normalized tree conversions.
- Paired with `m2convert.def` for Modula-2-side access and `m2convert.cc` for implementation.

## Risks
- The coexistence of `m2convert_ConvertToPtr` and `m2convert_convertToPtr` is easy to confuse; they differ in naming convention and apparent purpose.
- The parameter name typo `location_t location_t` in `m2convert_ConvertToPtr` is harmless to the compiler but signals weak API hygiene.
- Any drift from `m2convert.def` will break the Modula-2-to-C binding contract.

## Test/build signals
- This file itself has no tests.
- Successful build requires consistent inclusion order so `tree` and `location_t` are visible; that is typical GCC front-end header coupling rather than a standalone API design.
