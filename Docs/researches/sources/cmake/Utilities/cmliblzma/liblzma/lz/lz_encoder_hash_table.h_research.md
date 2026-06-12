# Research: sources/cmake/Utilities/cmliblzma/liblzma/lz/lz_encoder_hash_table.h

## Purpose
Supplies a generated 256-entry hash table used on some big-endian builds so LZ hash calculations match little-endian output bit-for-bit.

## Important APIs/Data Structures
- `const uint32_t lzma_lz_hash_table[256]`: generated lookup table derived from CRC32-style values.

## Control Flow
This header contains only static data, no executable control flow.

## Dependencies
It is included conditionally by `lz_encoder.c` when building on big-endian systems without `HAVE_SMALL`.

## Integration Points
Referenced indirectly through the `hash_table` macro in `lz_encoder_hash.h`, which lets the same hash macros use either this generated table or the runtime CRC table.

## Risks
If the generated constants ever drift from the intended CRC32 table values, encoder determinism across architectures breaks. Because the file is generated, manual edits are also a maintenance risk.

## Test/Build Signals
The best signal is cross-platform compression-output equivalence. Build systems must include this header only in the intended big-endian configuration.
