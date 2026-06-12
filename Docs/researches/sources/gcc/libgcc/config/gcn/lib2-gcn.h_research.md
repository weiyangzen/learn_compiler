# Research: sources/gcc/libgcc/config/gcn/lib2-gcn.h

## Purpose
Defines the scalar/vector typedefs and helper prototypes shared across the GCN-specific libgcc arithmetic sources. It is the local ABI contract for widths, vector lane layouts, and exported helper names.

## Important APIs/Data Structures
- Mode-based scalar typedefs such as `SItype`, `DItype`, and `TItype`.
- Vector typedef families from `v2*` through `v64*` for integer and floating element types.
- `VECTOR_PROTOTYPES` declares the exported vector divide/modulo helper families for each supported lane count.

## Control Flow
The header is declarative. Its only control flow is preprocessor expansion of repeated prototype families and cleanup of the helper macro afterward.

## Dependencies
Depends on GCC mode and vector-size attributes matching amdgcn ABI expectations.

## Integration Points
Included by the scalar and vector arithmetic helpers in this subset, so it ties all GCN helper implementations to the same symbol and width conventions.

## Risks
ABI drift is the main risk: a width mismatch here can compile cleanly and still corrupt helper call/return behavior or vector packing.

## Test/Build Signals
Build signals are clean compilation and linkage of all referenced vector helper symbols.
