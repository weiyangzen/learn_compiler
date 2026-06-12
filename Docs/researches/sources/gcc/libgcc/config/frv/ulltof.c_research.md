# Research: sources/gcc/libgcc/config/frv/ulltof.c

## Purpose
This file provides the FR-V helper that converts `unsigned long long` to `float`.

## Important APIs/Data Structures
- Exports `float __ulltof (unsigned long long a)`.

## Control Flow
- Direct scalar conversion only.

## Dependencies
- Standard C conversion semantics.

## Integration Points
- FR-V ABI conversion helper paired with the other trivial wrappers in this directory.

## Risks
- Precision loss on large inputs is expected behavior, not a file-local bug.

## Test/Build Signals
- Wide-value conversion tests are the practical signal.
