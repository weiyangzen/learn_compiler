# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/inf-compare-2-float.c

## Purpose
This source checks floating-point comparison semantics involving infinity or NaN cases for `inf-compare-2-float.c`. It exists to catch transforms that drop required exception behavior or mis-handle unordered comparisons.

## Important APIs/Data Structures
Important APIs are the builtin classifiers and constructors referenced in the file, notably `__builtin_nan`, `__builtin_inf`, plus `fetestexcept` when the test tracks floating-point exception state. Functions: `main`. Builtin surface: `__builtin_nan`, `__builtin_inf`.

## Control Flow
The typical control flow initializes a volatile input, performs one comparison expression, and then validates both the boolean result and any expected floating-point exception flags before exiting or aborting.

## Dependencies
Direct includes: `fenv.h`.

## Integration Points
Integration points include IEEE option bundles from DejaGnu, target effective-target predicates for `fenv` support, and optimizer passes that must not fold comparisons in a way that suppresses invalid exceptions. Relevant DejaGnu hooks include `dg-add-options ieee `, `dg-require-effective-target fenv_exceptions `, `dg-additional-options "-fno-tree-dominator-opts -fno-tree-vrp" `.

## Risks
Risks are silent behavior changes from value-range reasoning, compare simplification, or backend compare lowering that treats NaNs and infinities as ordinary values.

## Test/Build Signals
This file is exercised in `unspecified` mode. Signals come from `dg-add-options ieee`, `dg-require-effective-target` predicates for exception support, and runtime checks on both comparison results and `FE_INVALID` state.
