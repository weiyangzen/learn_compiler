# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/fp2-struct-check.h

## Purpose
Provides field-by-field validators for the `fp2-struct` aggregate types so ABI tests can detect corrupted member order, padding, or calling convention mismatches.

## Important APIs/Data Structures
Direct function bodies in this file include `checkSfd`, `checkSfl`, `checkSdf`, `checkSdl`, `checkSlf`, `checkSld`, `checkSfdl`, `checkSfld`, `checkSdfl`, `checkSdlf`, `checkSlfd`, `checkSldf`.

## Control Flow
Each helper inspects one incoming aggregate and triggers the test framework failure path on the first mismatching field. The file therefore acts as the callee-side oracle for sibling compatibility tests.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `fp2-struct` test family, not a standalone executable test.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state.
