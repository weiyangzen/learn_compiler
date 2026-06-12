# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/fastpos_table.c

## Purpose
Stores the generated `lzma_fastpos[]` lookup table used by the default table-based distance-slot computation in `fastpos.h`.

## Important APIs/Data Structures
- `const uint8_t lzma_fastpos[1 << FASTPOS_BITS]`: generated table mapping reduced distance prefixes to slot bases.

## Control Flow
There is no executable control flow; this file is pure generated data.

## Dependencies
Includes `common.h` and `fastpos.h` so the table declaration and `FASTPOS_BITS` stay synchronized with the consumer logic.

## Integration Points
Linked into builds that use the table-based `get_dist_slot()` path. The table is consumed directly by inline logic in `fastpos.h`.

## Risks
As generated data, the primary risk is divergence from the generator or accidental manual edits. Since the table is large and opaque, corruption is hard to spot by inspection.

## Test/Build Signals
The key signal is consistency with `fastpos_tablegen.c` output and end-to-end compression correctness for distance-slot encoding.
