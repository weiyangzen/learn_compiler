# Research: sources/gcc/libgcc/config/frv/umodi.c

## Purpose
This file provides the FR-V helper for unsigned integer modulo.

## Important APIs/Data Structures
- Exports `unsigned int __umodi (unsigned int a, unsigned int b)`.

## Control Flow
- Returns `a % b` directly.

## Dependencies
- None beyond standard unsigned modulo semantics.

## Integration Points
- Small ABI-visible helper complementing `modi.c`.

## Risks
- Minimal.

## Test/Build Signals
- Basic unsigned modulo coverage is sufficient.
