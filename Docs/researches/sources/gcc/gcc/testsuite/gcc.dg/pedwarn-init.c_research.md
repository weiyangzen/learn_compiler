# Research: sources/gcc/gcc/testsuite/gcc.dg/pedwarn-init.c

## Purpose
Collects pedantic initializer diagnostics for vectors, scalars, arrays, designated initializers, parenthesized strings, unions, and flexible array members.

## Important APIs/Data Structures
- Types/classes: `S`, `u`, `initializer`.
- Key callable symbols: `__attribute__`.

## Control Flow
The file is almost entirely a list of global initializers chosen to trigger one standards diagnostic each; no runtime behavior is needed.

## Dependencies
- Key harness options: `-std=gnu99 -Wpedantic`.

## Integration Points
- Integration point: standards/pedantic diagnostics for initializer parsing and semantic checks.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 11 warnings.
