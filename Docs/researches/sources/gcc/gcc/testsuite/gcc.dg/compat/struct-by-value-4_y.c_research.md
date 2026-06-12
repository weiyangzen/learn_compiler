# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-by-value-4_y.c

## Purpose
Builds the callee-side harness for arrays of locally defined mini-structs (`Sc`, `Ss`, `Si`, `Ssc`, `Sis`, `Scsi`, `Scis`) with lengths 0..15 by defining initializers or validators that confirm every received struct member matches the expected sequence.

## Important APIs/Data Structures
Locally defined aggregate types include `Sc`, `Ss`, `Si`, `Ssc`, `Sis`, `Scsi`, `Scis`. Key macros include `T`. Direct function bodies in this file include `initSc`, `initSs`, `initSi`, `initSsc`, `initSis`, `initScsi`, `initScis`.

## Control Flow
The y-side files mirror the x-side contracts by defining the initializers or validators that confirm each incoming struct instance still carries the expected per-field progression. Many variants also walk `va_list` to validate variadic by-value passing.

## Dependencies
Direct includes: `stdarg.h`, `compat-common.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Variadic paths are a common failure surface here because the ABI can classify fixed and variadic arguments differently.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
