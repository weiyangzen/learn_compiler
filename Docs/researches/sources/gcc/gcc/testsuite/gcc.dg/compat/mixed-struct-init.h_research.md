# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/mixed-struct-init.h

## Purpose
Supplies initialization helpers for the `mixed-struct` aggregate set so tests can populate each layout with predictable value sequences.

## Important APIs/Data Structures
Direct function bodies in this file include `initScd`, `initScdc`, `initSd`, `initSdi`, `initScsds`, `initScsdsc`, `initScsdis`, `initScsdisc`, `initSsds`, `initSsdsc`, `initScssdss`, `initScssdssc`.

## Control Flow
Each helper writes a deterministic ascending value pattern into one aggregate instance. Callers typically invoke these helpers before dispatching the struct by value to another translation unit.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `mixed-struct` test family, not a standalone executable test.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
