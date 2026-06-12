# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_ldm.h

## Purpose
Defines the public API for long distance matching support: table sizing, parameter adjustment, long-range sequence generation, and the handoff from raw LDM sequences into block compression.

## Important APIs/Data Structures
- `ZSTD_LDM_DEFAULT_WINDOW_LOG` exposes the default LDM window limit.
- `ZSTD_ldm_fillHashTable()` preloads an LDM state from dictionary or prior data.
- `ZSTD_ldm_generateSequences()` generates `RawSeqStore_t` entries from source bytes.
- `ZSTD_ldm_blockCompress()` consumes those raw sequences while delegating literal compression to a normal block compressor.
- `ZSTD_ldm_skipSequences()` and `ZSTD_ldm_skipRawSeqStoreBytes()` advance raw sequence stores when bytes are not block-compressed through the normal path.
- `ZSTD_ldm_getTableSize()`, `ZSTD_ldm_getMaxNbSeq()`, and `ZSTD_ldm_adjustParameters()` provide sizing and configuration support.

## Control Flow
- This header is declarative; runtime control lives in `zstd_ldm.c`.
- The documented flow is:
  update the window for all input,
  optionally fill hash tables,
  generate raw long-distance sequences,
  then either compress blocks through `ZSTD_ldm_blockCompress()` or skip bytes with the helper APIs.
- The comments explicitly describe the sequencing contract, especially around chunked input and sequence-store capacity.

## Dependencies
- Includes `zstd_compress_internal.h` for LDM parameter/state types and `../zstd.h` for `ZSTD_CCtx`-level public types.
- The declarations are implemented by `zstd_ldm.c` and integrate with normal block compressor selection elsewhere in the compression subsystem.

## Integration Points
- Serves as the contract boundary between core compression orchestration and LDM internals.
- The comments define how callers should coordinate window updates, raw sequence store sizing, and block-sized compression.
- The API also bridges dictionary loading with long-distance matching through `ZSTD_ldm_fillHashTable()`.

## Risks
- Misusing the sequencing contract is the main hazard: callers must keep window state current and must not mix `ZSTD_ldm_skipSequences()` with `ZSTD_ldm_skipRawSeqStoreBytes()` on the same data stream incorrectly.
- `ZSTD_ldm_blockCompress()` never reports errors, so callers must validate prerequisites before entering it.

## Test/Build Signals
- The header comments encode several important behavioral expectations that should be reflected in tests: sequence-store capacity, oversized matches spanning blocks, and skipped-byte synchronization.
- Build coverage should ensure the declared LDM API remains consistent with the underlying type definitions in `zstd_compress_internal.h`.
