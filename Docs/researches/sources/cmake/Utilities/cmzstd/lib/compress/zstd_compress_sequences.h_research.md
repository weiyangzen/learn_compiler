# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress_sequences.h

## Purpose
This header publishes the internal interface for sequence entropy mode selection, FSE table construction, and sequence bitstream encoding.

## Important APIs/Data Structures
- `ZSTD_DefaultPolicy_e` communicates whether static/default FSE tables may be selected.
- `ZSTD_selectEncodingType()` exposes the encoding-mode decision logic for a symbol alphabet.
- `ZSTD_buildCTable()` exposes FSE table construction and serialized header generation.
- `ZSTD_encodeSequences()` exposes final sequence bitstream emission.
- `ZSTD_fseBitCost()` and `ZSTD_crossEntropyCost()` expose cost-estimation helpers used by higher-level entropy statistics builders.

## Control Flow
The header itself is declarative. It defines the sequencing used by callers:
1. count symbol frequencies and decide encoding type;
2. build or reuse the matching CTable and serialize any required table description;
3. encode the actual sequence stream with the chosen tables.

## Dependencies
- Includes `zstd_compress_internal.h` for `SeqDef`, core constants, and common types.
- Includes `../common/fse.h` and `../common/zstd_internal.h` for FSE and format enums.

## Integration Points
- Imported by entropy-statistics builders and block/superblock encoders.
- Bridges sequence generation (`SeqStore_t`, code tables) with the entropy layer that serializes sequences into the zstd block format.
- The exposed cost helpers enable callers to make higher-level compression decisions without duplicating FSE internals.

## Risks
- The signatures are tightly coupled to internal format tables and workspace conventions. Small API changes will cascade across multiple compression modules.
- The header exposes low-level parameters such as `defaultNorm`, `prevCTableSize`, and `longOffsets`; misuse is easy if a caller is not already aligned with zstd’s internal conventions.

## Test/Build Signals
- Compile-time integration is the main signal here: implementation and call sites must agree on FSE table sizes, max symbol ranges, and code-table layouts.
- Because the functions are format-critical, any mismatch will usually surface as compression/decompression failures rather than isolated unit-test breaks.
