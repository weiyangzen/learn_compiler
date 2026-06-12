# Research: sources/gcc/libgcc/config/frv/ulltod.c

## Purpose
This file provides the FR-V helper that converts `unsigned long long` to `double`.

## Important APIs/Data Structures
- Exports `double __ulltod (unsigned long long a)`.

## Control Flow
- Directly returns the converted value.

## Dependencies
- Standard C conversion semantics.

## Integration Points
- ABI-visible conversion helper for FR-V.

## Risks
- Low, aside from usual wide-integer-to-float precision limits.

## Test/Build Signals
- Wide-value conversion tests are appropriate.
