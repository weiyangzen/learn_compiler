# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/fp2-struct-init.h

## Purpose
Provides deterministic initializers for the `fp2-struct` aggregate types so caller and callee translation units can agree on expected field values.

## Important APIs/Data Structures
Direct function bodies in this file include `initSfd`, `initSfl`, `initSdf`, `initSdl`, `initSlf`, `initSld`, `initSfdl`, `initSfld`, `initSdfl`, `initSdlf`, `initSlfd`, `initSldf`.

## Control Flow
Each helper writes a deterministic ascending value pattern into one aggregate instance. Callers typically invoke these helpers before dispatching the struct by value to another translation unit.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `fp2-struct` test family, not a standalone executable test.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
