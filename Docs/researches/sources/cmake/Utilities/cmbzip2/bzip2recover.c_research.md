# Research: sources/cmake/Utilities/cmbzip2/bzip2recover.c

## Purpose
This standalone utility scans a damaged `.bz2` file for recoverable block boundaries and writes each detected block into a separate synthetic `.bz2` output file. It is a salvage tool, not part of normal compression or decompression.

## Important APIs/Data Structures
- `BitStream` is the central I/O abstraction, carrying a `FILE*`, a bit buffer, a live-bit count, and a mode (`r` or `w`).
- Helpers `bsOpenReadStream`, `bsOpenWriteStream`, `bsGetBit`, `bsPutBit`, `bsPutUChar`, `bsPutUInt32`, and `bsClose` implement the bit-level reader/writer used for scanning and rewriting recovered blocks.
- Global arrays `bStart`, `bEnd`, `rbStart`, and `rbEnd` track candidate and accepted block bit ranges, while constants such as `BLOCK_HEADER_HI/LO`, `BLOCK_ENDMARK_HI/LO`, and `BZ_MAX_HANDLED_BLOCKS` define the marker vocabulary and capacity.
- `MaybeUInt64` abstracts file-position width so the tool can track bit offsets beyond 32 bits on compilers with 64-bit integer support.

## Control Flow
- `main()` validates the argument count and filename length, opens the damaged input, and performs a first pass over the bitstream searching for block-header or end-marker signatures.
- During the first pass it records block start/end bit positions, prints ranges for sufficiently large recovered spans, and rejects files where no plausible block boundaries were found.
- It then reopens the input for a second pass, walks the bitstream again, and for each accepted recovered span creates a new output filename, writes a fresh bzip2 header, copies the block bits, appends an end marker plus the captured block CRC, and closes the output file.
- The program finishes after all recorded blocks are emitted, printing progress along the way and exiting nonzero on read/write/allocation failures or when no recoverable blocks were found.

## Dependencies
- The file uses only stdio/stdlib/string/errno and its own bitstream logic; it does not depend on libbzip2 APIs.
- Recovery quality depends on the `.bz2` bitstream format remaining consistent with the hard-coded header and end-marker constants.

## Integration Points
- This utility is bundled alongside the other bzip2 sources by `Utilities/Scripts/update-bzip2.bash` and is referenced from `bzip2.c` as the suggested recovery path after failed integrity tests.
- It is not part of the `cmbzip2` library target in `Utilities/cmbzip2/CMakeLists.txt`; it remains an auxiliary upstream program source.

## Risks
- The source comments openly call the implementation a hack; it relies on heuristic boundary detection and manual bitstream reconstruction, so malformed inputs can still defeat recovery or produce partial output.
- The fixed `BZ_MAX_HANDLED_BLOCKS` cap and platform-dependent width of `MaybeUInt64` can limit recovery of very large archives unless recompiled with wider integer support.
- Because recovered files are synthesized from detected block spans, success does not guarantee semantic completeness of the original archive.

## Test/Build Signals
- The most relevant signal is whether the tool can recover known blocks from intentionally corrupted `.bz2` fixtures and whether those outputs decompress successfully.
- Its verbose progress output about found block ranges and emitted `recNNNNN...` files is the primary runtime diagnostic surface.
