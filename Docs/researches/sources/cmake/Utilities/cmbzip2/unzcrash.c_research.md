# Research: sources/cmake/Utilities/cmbzip2/unzcrash.c

## Purpose
This file is a robustness test harness for decompression of corrupted data. It compresses an input file into memory and then flips every single bit of the compressed output one at a time, checking that decompression never causes invalid memory behavior.

## Important APIs/Data Structures
It uses the public buffer-to-buffer APIs `BZ2_bzBuffToBuffCompress` and `BZ2_bzBuffToBuffDecompress` from `bzlib.h`. Its main data structures are three fixed global buffers: `inbuf`, `outbuf`, and `zbuf`, sized around the `M_BLOCK` and `M_BLOCK_OUT` constants.

## Control Flow
`main()` requires a single filename, reads up to `M_BLOCK` bytes into `inbuf`, compresses that payload into `zbuf`, and asserts that compression succeeded. It then iterates over every bit position in the compressed output, flips that bit with `flip_bit()`, attempts decompression into `outbuf`, reports the returned status string, and if decompression unexpectedly succeeds, validates the full restored payload byte-for-byte before restoring the flipped bit and continuing.

## Dependencies
The file depends on `<stdio.h>`, `<assert.h>`, and `bzlib.h`.

## Integration Points
This program stress-tests the error handling paths implemented in `bzlib.c` and `decompress.c`, especially malformed-input detection and output safety.

## Risks
The harness is intentionally extremely slow because it tests every one-bit corruption case. It is bounded to 1 MB input and uses large static buffers, so it is not suitable for arbitrary file sizes. The manual `bzerrorstrings` array also assumes the status code layout exported by the library.

## Test/Build Signals
The file is itself a test signal: it exists specifically to detect crashes or invalid accesses on corrupted compressed data. The comment warns that even small inputs can take hours, which implies it is more of a stress or offline regression tool than a routine unit test.
