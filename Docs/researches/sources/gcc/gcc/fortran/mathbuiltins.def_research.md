# Research: sources/gcc/gcc/fortran/mathbuiltins.def

## Purpose
`mathbuiltins.def` is a table-definition file, not ordinary executable code. It enumerates floating-point and math-related builtins that the GNU Fortran front end maps into GCC builtin declarations and intrinsic handling, using preprocessor macros supplied by the includer.

## Important APIs and Data Structures
- Macro-driven records:
  `DEFINE_MATH_BUILTIN`, `DEFINE_MATH_BUILTIN_C`, and `OTHER_BUILTIN`.
- Each `DEFINE_MATH_BUILTIN*` entry carries:
  an internal code token, the builtin name string, and an argument-type selector used by the includer.
- `DEFINE_MATH_BUILTIN_C` marks entries that also have complex variants.
- `OTHER_BUILTIN` covers floating-point helpers that are not direct Fortran intrinsics but still need typed builtin variants, constness metadata, or quad-precision support.
- Representative covered operations include:
  transcendentals (`sin`, `cos`, `exp`, `log`), special functions (`erf`, `tgamma`, `lgamma`, Bessel-family names), fused/rounding helpers (`fma`, `rint`, `round`), and utility functions such as `copysign`, `nextafter`, and `scalbn`.

## Control Flow
- The file itself has no runtime control flow.
- Its effective control flow comes from repeated inclusion under different macro definitions.
  The includer expands each line into declarations, enums, tables, or builtin-registration code depending on context.
- The split between `DEFINE_MATH_BUILTIN*` and `OTHER_BUILTIN` expresses two distinct registration paths:
  direct Fortran intrinsic mapping versus auxiliary floating-point builtin support.

## Dependencies
- The file depends entirely on external macro definitions being in scope before inclusion.
- The leading comment references `f95-lang.cc` as the place where `ARGTYPE` conventions are interpreted.
- It is therefore coupled to the Fortran front end’s builtin-registration machinery rather than to parser code.

## Integration Points
- Consumers include this file to generate synchronized builtin metadata without manually duplicating long tables.
- The direct intrinsic entries integrate with the front end’s math intrinsic lowering and builtin declaration setup.
- The `OTHER_BUILTIN` entries integrate with generic floating-point helper mapping, including variant selection for float, double, long double, and quad modes.
- Because it is definition-driven, this file is part of the compile-time data pipeline rather than a runtime subsystem.

## Risks
- Macro-table files are easy to break silently if an entry’s code token, name string, or argument-type selector drifts from what the includer expects.
- Since there is no local type checking inside the file, mistakes usually surface only in generated declarations or at builtin-lookup/runtime behavior.
- Reordering or removing entries can affect any generated enums or tables that assume stable expansion order.
- Complex-variant coverage is encoded structurally through macro choice; using the wrong macro changes semantic availability.

## Test/Build Signals
- The main build signal is whether the including front-end sources still compile after preprocessing this table.
- Useful regression signals are intrinsic-resolution tests and builtin-lowering tests for the named math functions, especially functions with special argument-type codes like `atan2`, `jn`, and `yn`.
- Failures from this file often appear indirectly as missing builtin declarations, wrong overload selection, or front-end intrinsic mapping errors rather than parser failures.
