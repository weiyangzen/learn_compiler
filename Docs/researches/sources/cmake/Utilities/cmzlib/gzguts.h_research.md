# Research: sources/cmake/Utilities/cmzlib/gzguts.h

## Purpose
`gzguts.h` is the private support header for the gzip convenience layer. It centralizes portability shims, internal gzip mode constants, the `gz_state` layout, and shared helper declarations used by `gzlib.c`, `gzread.c`, `gzwrite.c`, and `gzclose.c`.

## Important APIs/data structures
- Portability and visibility macros: `ZLIB_INTERNAL`, `local`, platform-specific `open/read/write/close` mappings, `snprintf`/`vsnprintf` compatibility handling.
- Buffer and mode constants:
  - `GZBUFSIZE`
  - `GZ_NONE`, `GZ_READ`, `GZ_WRITE`, `GZ_APPEND`
  - `LOOK`, `COPY`, `GZIP`
- Main private type: `gz_state`, containing:
  - Exposed `gzFile_s x` fields used by macros like `gzgetc`.
  - File descriptor/path and buffer bookkeeping.
  - Read-path state: `direct`, `how`, `start`, `eof`, `past`.
  - Write-path state: `level`, `strategy`, `reset`.
  - Seek staging: `skip`, `seek`.
  - Error state: `err`, `msg`.
  - Embedded `z_stream strm` used for inflate/deflate.
- Shared helper declarations: `gz_error()`, Windows-only `gz_strwinerror()`, `gz_intmax()`, `GT_OFF()`.

## Control flow
- The header encodes the gzip layer’s internal state machine rather than implementing it:
  - `LOOK` means inspect input for gzip magic.
  - `COPY` means operate transparently on raw bytes.
  - `GZIP` means route through inflate.
- `gz_state` is designed so the same object can support both read and write paths, with some fields meaningful only for one direction.

## Dependencies
- Includes `stdio.h`, `zlib.h`, standard library headers, `fcntl.h`, and platform-specific system headers.
- Depends on zlib public types like `gzFile`, `z_stream`, `z_off64_t`, and allocator/checksum interfaces indirectly used by the `.c` files.

## Integration points
- `gzlib.c` uses it for stream creation, error handling, seek bookkeeping, and shared metadata.
- `gzread.c` and `gzwrite.c` rely on the exact `gz_state` layout for their buffering and zlib stream interactions.
- The public `gz*` APIs expose an opaque `gzFile`; this header defines the private object that backs that handle.

## Risks
- It is an internal header with platform conditionals for Windows, large-file APIs, and legacy C runtimes; portability regressions are a primary risk area.
- `mode` constants double as weak handle-integrity checks. Reusing or corrupting freed `gz_state` memory could still produce confusing behavior.
- The embedded `z_stream` means read and write logic share one object but must respect mode-specific initialization paths; partial initialization bugs can be subtle.
- Preprocessor substitutions for libc functions can vary significantly by build target, so accidental macro drift can break file I/O or formatting on only one platform family.

## Test/build signals
- Cross-platform builds are the main signal here: Windows, POSIX, and large-file configurations all exercise distinct macro branches.
- `GT_OFF()` and `gz_intmax()` support seek/size overflow checks; large-offset tests are useful after changes.
- Transparent/raw read mode, gzip read mode, and gzip write mode each depend on different subsets of `gz_state`, so all three should be covered in integration tests.
