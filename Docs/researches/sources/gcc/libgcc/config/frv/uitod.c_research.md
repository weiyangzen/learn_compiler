# Research: sources/gcc/libgcc/config/frv/uitod.c

## Purpose
This file provides the FR-V helper that converts `unsigned int` to `double`.

## Important APIs/Data Structures
- Exports `double __uitod (unsigned int a)`.

## Control Flow
- Returns `a` as a `double` directly.

## Dependencies
- Standard C conversion semantics only.

## Integration Points
- Implements an FR-V ABI helper name that may be aliased from generic libgcc conversion helpers.

## Risks
- Low risk; behavior depends on normal C conversion lowering.

## Test/Build Signals
- Conversion tests around large unsigned values are the useful signal.
