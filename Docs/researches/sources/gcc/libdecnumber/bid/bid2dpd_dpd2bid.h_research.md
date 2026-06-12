# Research: sources/gcc/libdecnumber/bid/bid2dpd_dpd2bid.h

## Purpose
This header is the data table payload for BID/DPD conversion. It packages reciprocal constants, shift scales, and large decode/encode lookup tables so the conversion code can avoid expensive general-purpose decimal decomposition logic at runtime.

## Important APIs/Data Structures
The important data structures are `reciprocals10_128`, `recip_scale`, `short_recip_scale`, `reciprocals10_64`, and the conversion tables `d2b`, `d2b2`, `d2b3`, `d2b4`, `d2b5`, `d2b6`, `b2d`, `b2d2`, `b2d3`, `b2d4`, and `b2d5`. All are `static const`, which makes this header intended for inclusion into a single implementation unit rather than shared as a separately linked object.

## Control Flow
The header itself has no executable control flow. Its logical role is to provide precomputed mappings that the implementation file indexes during width-specific conversion steps. The decode tables map 10-bit DPD chunks to decimal-value fragments at different magnitudes, while the encode tables map decimal triplets into DPD bit patterns positioned for different chunk slots.

## Dependencies
The file depends on `UINT64` and `UINT128` from `bid-dpd.h`. It is tailored to `bid2dpd_dpd2bid.c`, which assumes the exact names and magnitudes of these arrays during 32-, 64-, and 128-bit conversion.

## Integration Points
The only listed direct integration point is the inclusion from `bid2dpd_dpd2bid.c`. Through that file, the tables indirectly serve every BID decimal wrapper and host bridge in this subset.

## Risks
Because the header is table-heavy and `static const`, accidental duplication into multiple compilation units would bloat binaries and risk divergence if copied incorrectly. Table corruption would likely compile cleanly but generate numerically wrong conversions. The reciprocal arrays also encode algorithmic assumptions about chunk sizes and scaling used by the 64-bit and 128-bit paths, so they are coupled to the arithmetic macros in the `.c` file.

## Test/Build Signals
`Makefile.in` lists this file as a direct dependency of `bid2dpd_dpd2bid.o`, so edits force recompilation of the core converter. There are no comments indicating generated provenance, but the size and shape strongly suggest mechanically derived conversion tables that should be verified through round-trip conversion tests rather than hand inspection.
