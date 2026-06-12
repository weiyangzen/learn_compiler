# Research: sources/cmake/Utilities/cmzstd/lib/common/fse_decompress.c

## Purpose
`fse_decompress.c` implements the FSE decode-table builder and the block decompression path. It turns serialized normalized counts into a runtime `FSE_DTable`, then drives the bitstream decoder to regenerate the original byte stream.

## Important APIs/data structures
- `FSE_buildDTable_wksp()` is the public table-construction entry point in this file.
- `FSE_decompress_wksp_bmi2()` is the public decompression entry point with optional BMI2 dispatch.
- `FSE_buildDTable_internal()` performs the real table build and consumes caller-provided workspace.
- `FSE_decompress_usingDTable_generic()` is the core decode loop used for both fast and safe modes.
- `FSE_DecompressWksp` stores the temporary normalized count table before the decode table is built into the rest of the workspace.
- Table metadata comes from `FSE_DTableHeader` and `FSE_decode_t` definitions in `fse.h`.

## Control flow
- `FSE_buildDTable_internal()` validates the workspace size, `maxSymbolValue`, and `tableLog` first.
- It initializes the decode table header, places low-probability (`-1`) symbols at the high end of the table, and tracks next-state counters in `symbolNext`.
- It then spreads symbols across the table. There are two distinct paths:
  - A fast two-stage path when no low-probability area was reserved, using a temporary `spread` buffer and unrolled placement.
  - A general placement path that skips the reserved low-probability range and verifies the permutation ends at position zero.
- After spreading, it computes each entry’s `nbBits` and `newState` from `symbolNext` and `ZSTD_highbit32()`.
- `FSE_decompress_wksp_body()` reads normalized counts with `FSE_readNCount_bmi2()`, checks `tableLog <= maxLog`, carves the workspace into the `ncount` area, the destination `FSE_DTable`, and scratch space, then builds the table.
- It reads `fastMode` from the table header and dispatches to `FSE_decompress_usingDTable_generic()` with either `FSE_decodeSymbolFast()` or `FSE_decodeSymbol()`.
- `FSE_decompress_usingDTable_generic()` initializes the bitstream and two decoder states, decodes four symbols per main-loop iteration when possible, then drains the tail carefully while checking for destination overflow and bitstream completion.
- `FSE_decompress_wksp_bmi2()` is only a thin dispatcher between the default and BMI2-targeted bodies when `DYNAMIC_BMI2` is enabled at build time.

## Dependencies
- `fse.h` supplies table layout, decode helpers, constants, and workspace macros.
- `bitstream.h` provides the `BIT_DStream_t` machinery and refill/status APIs.
- `zstd_deps.h` contributes `ZSTD_memcpy()`.
- `bits.h` contributes `ZSTD_highbit32()` for deriving decode transition widths.
- `debug.h`, `compiler.h`, and `error_private.h` provide assertions, inlining/target attributes, and error construction.

## Integration points
- Callers from the zstd decompression pipeline can either build a reusable table with `FSE_buildDTable_wksp()` or decode a whole block directly with `FSE_decompress_wksp_bmi2()`.
- The BMI2 split aligns with `portability_macros.h` feature detection and lets higher-level code pass runtime CPU capability information down the stack.
- The implementation relies on the exact workspace sizing formulas published in `fse.h`, so integration code typically allocates by macro rather than by reproducing the layout manually.

## Risks
- The workspace partitioning is strict. If a caller under-allocates despite using the advanced API, the file returns errors early, but any future layout drift between macros and implementation would be dangerous.
- `fastMode` correctness matters. Using the fast symbol decoder when a high-probability symbol exists would decode corrupted output.
- The main decode loop assumes exact compressed-source sizing; truncated or oversized `cSrcSize` is treated as corruption or can terminate early with `dstSize_tooSmall`.
- The optimized spreading path intentionally overwrites up to 8 bytes beyond the current logical end of the temporary `spread` fill, so its padding assumption must remain synchronized with the workspace macro.

## Test/build signals
- The file includes static assertions tying the `FSE_DecompressWksp` layout to `FSE_DTable` alignment and ensuring symbol-count array parity.
- Error paths are explicit for `maxSymbolValue_tooLarge`, `tableLog_tooLarge`, generic malformed table layouts, corruption detection, and small destination buffers; these are clear negative-test targets.
- `DYNAMIC_BMI2` compilation produces an additional target-attributed body, so build coverage should include both BMI2-enabled and baseline toolchains.
