# Research: sources/distcc/lzo/testmini.c

## Purpose
`testmini.c` is a minimal standalone validation program for the bundled miniLZO library. It demonstrates the expected initialization and buffer-management sequence and verifies that a compressed block can be decompressed back to its original contents.

## Important APIs/Data Structures
- Static buffers:
  - `in[IN_LEN]` with `IN_LEN` fixed at `128*1024`.
  - `out[OUT_LEN]` sized conservatively as `IN_LEN + IN_LEN / 16 + 64 + 3`.
- The `HEAP_ALLOC(var,size)` macro allocates aligned work memory in units of `lzo_align_t`.
- `wrkmem` is allocated with `LZO1X_1_MEM_COMPRESS`, matching the requirement published by `minilzo.h`.
- Runtime APIs used:
  - `lzo_version_string()`
  - `lzo_version_date()`
  - `lzo_init()`
  - `lzo_memset(...)`
  - `lzo1x_1_compress(...)`
  - `lzo1x_decompress(...)`

## Control Flow
- `main(...)` first suppresses unused-argument warnings with a dead conditional on `argc`/`argv`.
- It prints version metadata from the miniLZO library, then calls `lzo_init()` and aborts with exit code `3` if platform configuration validation fails.
- The input buffer is initialized to zeros, producing a deliberately compressible block.
- Compression is performed from `in` into `out`; on non-`LZO_E_OK` status the program exits with code `2`.
- If the compressed output is not smaller than the input, the program reports the data as incompressible and exits successfully because that is not considered a library error.
- Decompression restores data from `out` back into `in`, verifies both status and restored byte count, and exits with code `1` on failure.
- On success it prints a “simple compression test passed” message and returns `0`.

## Dependencies
- Standard headers: `<stdio.h>` and `<stdlib.h>`.
- Local dependency: `minilzo.h`, which in turn brings in the miniLZO type system and `lzo_init()` macro.

## Integration Points
- Serves as the clearest example consumer for `minilzo.c` and `minilzo.h`.
- Can be used by maintainers as a quick manual build target when updating the vendored LZO subset or moving distcc across toolchains.
- Its buffer-sizing pattern documents how downstream code should provision output and work-memory buffers for the compressor.

## Risks
- The test only exercises a trivially compressible all-zero payload, so it does not explore incompressible input, corrupted streams, boundary-length cases, or `lzo1x_decompress_safe()`.
- It overwrites the original input buffer during decompression, so it validates size restoration rather than byte-for-byte comparison against a preserved source buffer.
- Because it is a standalone demo, passing this test is only a smoke signal, not comprehensive algorithm validation.

## Test/Build Signals
- A successful run confirms that the vendored miniLZO library initializes cleanly and can round-trip one representative payload.
- Distinct exit codes (`1`, `2`, `3`) help distinguish decompression failure, compression failure, and initialization/platform failure during manual or scripted testing.
- The printed compressed size offers a quick sanity check that the library is actually compressing the zero-filled input effectively.
