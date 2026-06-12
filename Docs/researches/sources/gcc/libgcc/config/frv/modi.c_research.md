# Research: sources/gcc/libgcc/config/frv/modi.c

## Purpose
This file provides a trivial FR-V helper for signed integer modulo.

## Important APIs/Data Structures
- Exports `int __modi (int a, int b)`.

## Control Flow
- Returns `a % b` directly.

## Dependencies
- None beyond standard C integer semantics.

## Integration Points
- Supplies a small ABI-visible helper name expected by FR-V runtime conventions.

## Risks
- Very low; semantics are delegated entirely to the compiler's `%` lowering.

## Test/Build Signals
- Basic signed modulo tests are sufficient.
