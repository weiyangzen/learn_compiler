# Research: sources/cmake/Utilities/cmzlib/inflate.c

## Purpose
`inflate.c` implements the core DEFLATE decoder, including zlib/gzip/raw wrapper handling, the main bitstream state machine, dynamic Huffman table construction, window maintenance, dictionary support, synchronization after errors, state copying, and integrity-check validation.

## Important APIs/data structures
- Initialization/reset APIs: `inflateInit_()`, `inflateInit2_()`, `inflateResetKeep()`, `inflateReset()`, `inflateReset2()`, `inflateEnd()`.
- Main decode API: `inflate()`.
- Dictionary/header/check controls: `inflatePrime()`, `inflateGetDictionary()`, `inflateSetDictionary()`, `inflateGetHeader()`, `inflateValidate()`.
- Recovery/introspection APIs: `inflateSync()`, `inflateSyncPoint()`, `inflateCopy()`, `inflateUndermine()`, `inflateMark()`, `inflateCodesUsed()`.
- Internal helpers: `inflateStateCheck()`, `fixedtables()`, `updatewindow()`, `syncsearch()`.
- Main state: `struct inflate_state` from `inflate.h`, especially `mode`, `wrap`, `hold`, `bits`, `lencode`, `distcode`, `lens`, `codes`, `window`, `check`, and `head`.

## Control flow
- `inflateInit2_()` validates ABI compatibility, allocates `inflate_state`, stores it in `strm->state`, and delegates wrapper/window normalization to `inflateReset2()`.
- `inflateResetKeep()` zeros counters and restores the decoder to `HEAD`; `inflateReset()` additionally clears existing window history usage; `inflateReset2()` can reconfigure wrapper and window-bit settings, freeing the old window if necessary.
- `inflate()` is a large state machine over `inflate_mode`:
  - `HEAD` parses zlib headers or switches into gzip header parsing if magic bytes match and gzip is allowed.
  - Gzip sub-states `FLAGS`, `TIME`, `OS`, `EXLEN`, `EXTRA`, `NAME`, `COMMENT`, `HCRC` progressively parse optional header fields and optionally record them into a caller-supplied `gz_header`.
  - `DICTID`/`DICT` request a preset dictionary when the zlib header indicates one.
  - `TYPE`/`TYPEDO` read the next block type and route to stored, fixed, or dynamic decoding.
  - `TABLE`, `LENLENS`, and `CODELENS` build dynamic Huffman tables using `inflate_table()`.
  - `LEN`, `LENEXT`, `DIST`, `DISTEXT`, `MATCH`, and `LIT` decode block contents.
  - `CHECK` and optional gzip `LENGTH` validate trailer checksum and uncompressed size.
  - `DONE`, `BAD`, `MEM`, and `SYNC` represent terminal, error, allocation-failure, and recovery-search states.
- The function opportunistically enters `inflate_fast()` when enough buffered input and output space exist, offloading the hottest literal/match decode loop.
- `updatewindow()` maintains the circular history buffer after output is produced, allocating it lazily if needed.
- `inflateSync()` searches for the empty-stored-block marker used by `Z_SYNC_FLUSH`/`Z_FULL_FLUSH` to resume after corruption.

## Dependencies
- Includes `zutil.h`, `inftrees.h`, `inflate.h`, `inffast.h`, and conditionally `inffixed.h`.
- Uses checksum helpers `adler32()` and `crc32()`.
- Uses `inflate_table()` from `inftrees.c` to build decode tables.
- Uses `inflate_fast()` from `inffast.c` for the optimized path.

## Integration points
- Called directly by public zlib users and indirectly by `gzread.c`.
- Dictionary checks must match encoder-side `deflateSetDictionary()` behavior for zlib-wrapped streams.
- Gzip header parsing populates structures requested by callers via `inflateGetHeader()`.
- `inflateSync()` depends on encoder flush semantics produced by `deflate.c`, especially the empty stored block used in sync/full flushes.
- `inflateCopy()` supports cloning live decompression state for higher-level checkpointing use cases.

## Risks
- The state machine is complex and heavily macro-driven. Small edits can affect wrapper parsing, block decoding, trailer validation, or error propagation in non-local ways.
- Dynamic Huffman table building depends on fixed table-size constants and root-bit choices; changing those without coordinating `inftrees.h` risks overrunning the `codes` array.
- `inflate_fast()` entry/exit invariants must stay aligned with the generic decoder.
- `inflateUndermine()` and invalid-distance permissive modes intentionally weaken safety checks in some builds, so behavior differs by compile-time flags.
- Trailer check logic is wrapper-sensitive: zlib uses swapped Adler-32 handling, gzip uses CRC32 plus original length. Confusing those would break interoperability.

## Test/build signals
- Essential coverage includes raw/zlib/gzip streams, fixed and dynamic blocks, stored blocks, preset dictionaries, sync/full flush recovery, and corrupt-header/corrupt-data/corrupt-trailer failures.
- Compile-time switches with behavior impact: `GUNZIP`, `BUILDFIXED`, `MAKEFIXED`, `PKZIP_BUG_WORKAROUND`, `INFLATE_STRICT`, `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR`.
- `inflateCodesUsed()` and `inflateMark()` provide useful instrumentation points for low-level decoder tests.
- Large-output and window-wraparound cases are important because `updatewindow()` and match copying depend on them.
