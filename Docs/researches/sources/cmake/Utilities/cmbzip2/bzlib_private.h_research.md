# Research: sources/cmake/Utilities/cmbzip2/bzlib_private.h

## Purpose
This is the shared internal header for the bundled bzip2 implementation. It defines primitive aliases, assertions, constants, CRC and randomization macros, compressor/decompressor state structures, and the internal cross-file function declarations that the rest of the library uses.

## Important APIs/Data Structures
The two dominant data structures are `EState` for compression and `DState` for decompression. `EState` holds block-sorting buffers, run-length state, bitstream output state, symbol maps, CRCs, and Huffman/selector tables. `DState` holds the resumable decompression parser state, block reconstruction buffers (`tt` for fast mode or `ll16`/`ll4` for small mode), CRCs, symbol maps, and saved locals needed to suspend and resume decoding.

## Control Flow
The file defines the state constants that drive the rest of the implementation: compression modes (`BZ_M_RUNNING`, `BZ_M_FLUSHING`, `BZ_M_FINISHING`), compression phases (`BZ_S_INPUT`, `BZ_S_OUTPUT`), and a large decompression parser state machine from `BZ_X_MAGIC_1` through `BZ_X_CCRC_4`. CRC and randomization macros are used inline by both compressor and decompressor, so a large part of runtime behavior is encoded here as compile-time text substitution rather than functions.

## Dependencies
This header includes `bzlib.h`, plus standard headers for memory management and, in stdio-enabled builds, string and ctype helpers. It declares the internal functions supplied by `compress.c`, `decompress.c`, and `huffman.c`.

## Integration Points
Every bundled bzip2 `.c` file in this work item except the public test harnesses includes this header. `crctable.c` and `randtable.c` provide the external tables declared here. `bzlib.c` relies on `EState` and `DState` layout directly for stream initialization, teardown, and output handling.

## Risks
Many invariants are macro-based and therefore unchecked outside `AssertH`/`AssertD`, which makes misuse harder to debug. `EState` intentionally aliases the same backing buffers as `arr1`, `arr2`, `ptr`, `block`, `mtfv`, and `zbits`; that saves memory but makes the implementation sensitive to write ordering. `DState` persists a long list of saved locals, so resumable decode correctness depends on keeping that list synchronized with the parser logic.

## Test/Build Signals
`BZ_DEBUG`, `BZ_NO_STDIO`, and compiler-specific pragmas materially change behavior. The comment blocks and constants around code lengths and selector limits show explicit compatibility constraints with older bitstreams. The header’s fallbacks for `NULL` under `BZ_NO_STDIO` signal that portability problems have existed on some toolchains.
