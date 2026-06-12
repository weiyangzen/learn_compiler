# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-by-value-19_y.c

## Purpose
Builds the callee-side harness for heterogeneous aggregate types imported from `mixed-struct-*`, including double-heavy and float/int-interleaved layouts by defining initializers or validators that confirm every received struct member matches the expected sequence.

## Important APIs/Data Structures
Key macros include `T`. The file mainly works through extern entry points such as `checkScd`, `checkScdc`, `checkSd`, `checkSdi`, `checkScsds`, `checkScsdsc`, `checkScsdis`, `checkScsdisc`, `checkSsds`, `checkSsdsc`, `checkScssdss`, `checkScssdssc`.

## Control Flow
The y-side files mirror the x-side contracts by defining the initializers or validators that confirm each incoming struct instance still carries the expected per-field progression. Many variants also walk `va_list` to validate variadic by-value passing.

## Dependencies
Direct includes: `stdarg.h`, `compat-common.h`, `mixed-struct-defs.h`, `mixed-struct-init.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures. Several numbered variants share helper headers so the same aggregate catalog can be tested under many by-value calling patterns without redefining the underlying layouts.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Variadic paths are a common failure surface here because the ABI can classify fixed and variadic arguments differently.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
