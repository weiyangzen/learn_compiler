# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_compress_sequences.c

## Purpose
This file implements sequence entropy decisions and sequence bitstream encoding. It chooses FSE encoding modes for literal-length, offset, and match-length symbols; builds FSE tables and headers; and serializes `SeqDef` arrays into the compressed sequences section.

## Important APIs/Data Structures
- Cost helpers: `ZSTD_fseBitCost()`, `ZSTD_crossEntropyCost()`, `ZSTD_entropyCost()`, and `ZSTD_NCountCost()` estimate symbol coding cost using existing tables, default norms, or normalized-count headers.
- `ZSTD_selectEncodingType()` chooses `set_basic`, `set_rle`, `set_repeat`, or `set_compressed` for a symbol stream.
- `ZSTD_buildCTable()` constructs or reuses the actual `FSE_CTable` and optionally writes serialized normalized counts.
- `ZSTD_encodeSequences()` is the public sequence serializer, with default and BMI2-dispatched implementations using `ZSTD_encodeSequences_body()`.
- Local `ZSTD_BuildCTableWksp` holds normalization output and FSE build scratch space.

## Control Flow
- Encoding-mode selection starts in `ZSTD_selectEncodingType()`. For degenerate distributions it immediately selects basic or RLE; for faster strategies it uses heuristics; for lazier/higher-ratio strategies it computes estimated bit costs and picks the cheapest mode.
- `ZSTD_buildCTable()` then acts on the selected mode:
  - `set_rle` builds a one-symbol table and writes the repeated symbol.
  - `set_repeat` clones the previous table.
  - `set_basic` builds from the static default normalization.
  - `set_compressed` normalizes counts, writes the NCount header, and builds a new table.
- `ZSTD_encodeSequences_body()` initializes a bitstream and three FSE states from the last sequence, then iterates backward over the sequence array to emit FSE symbols and extra bits while honoring long-offset accumulator limits.
- `ZSTD_encodeSequences()` is just the dispatch shell, choosing a BMI2-specialized body when enabled at build/runtime.

## Dependencies
- Includes `zstd_compress_sequences.h`.
- Depends heavily on `../common/fse.h`, bitstream helpers, code tables (`LL_bits`, `ML_bits`), format constants (`MaxLL`, `MaxML`, `MaxOff`, default norms/logs), and the `SeqDef` layout from compression internals.
- Uses common macros and error helpers such as `FORWARD_IF_ERROR`, `RETURN_ERROR_IF`, `MEM_read16`, and `DEBUGLOG`.

## Integration Points
- Consumed by block emitters and superblock code to serialize the sequences section once sequence generation is complete.
- Shares the selected/rebuilt `FSE_CTable` state with surrounding block-state code through `ZSTD_fseCTables_t`.
- The encoded output is only valid if upstream code already generated matching `llCode`, `mlCode`, and `ofCode` arrays from the same `SeqDef` sequence stream.

## Risks
- Cost estimation is central to ratio/performance tradeoffs. Changes to heuristics or cost math can silently alter compatibility-relevant header choices and materially affect output size.
- `ZSTD_buildCTable()` intentionally decrements the last symbol count in compressed mode when possible; this subtle format optimization depends on exact upstream semantics.
- Backward iteration in `ZSTD_encodeSequences_body()` uses intentional unsigned underflow in the loop form. It is correct but easy to misread or break during refactoring.
- Long-offset handling has accumulator-flush corner cases that are architecture-sensitive (`MEM_32bits()`, `STREAM_ACCUMULATOR_MIN`).
- `ZSTD_fseBitCost()` returns `ERROR(GENERIC)` when a repeat table cannot represent current symbols; callers must treat that as “mode invalid”, not as a fatal compressor bug.

## Test/Build Signals
- The file contains many `assert()` checks on symbol ranges, table validity, and cost assumptions.
- Has dynamic BMI2 compilation paths, so cross-architecture build coverage matters.
- Decoder compatibility bugs are referenced from surrounding code comments in superblock logic; this file is part of that contract because its small outputs can trigger legacy decoder edge cases.
