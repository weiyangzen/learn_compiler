# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/small-struct-init.h

## Purpose
Populates the compact helper structs with predictable counters that make layout and value corruption easy to spot.

## Important APIs/Data Structures
Direct function bodies in this file include `initSc`, `initSs`, `initSi`, `initSsc`, `initScs`, `initSsi`, `initSis`, `initSic`, `initSci`, `initScsi`, `initScis`, `initSsci`.

## Control Flow
Each helper writes a deterministic ascending value pattern into one aggregate instance. Callers typically invoke these helpers before dispatching the struct by value to another translation unit.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `small-struct` test family, not a standalone executable test.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
