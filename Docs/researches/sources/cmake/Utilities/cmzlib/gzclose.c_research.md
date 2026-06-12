# Research: sources/cmake/Utilities/cmzlib/gzclose.c

## Purpose
`gzclose.c` provides the public `gzclose()` wrapper in its own translation unit so programs can link only the generic close entry point without necessarily pulling both read and write implementations into every binary.

## Important APIs/data structures
- Single exported API: `gzclose(gzFile file)`.
- Uses `gz_statep` from `gzguts.h` to inspect the stream mode.

## Control flow
- Validates `file != NULL`.
- Casts the opaque `gzFile` handle to `gz_statep`.
- Dispatches to `gzclose_r()` when `state->mode == GZ_READ`, otherwise to `gzclose_w()`.
- When `NO_GZCOMPRESS` is defined, the implementation is reduced to `gzclose_r()` only.

## Dependencies
- Includes `gzguts.h` for internal gzip state definitions and declarations of `gzclose_r()`/`gzclose_w()`.
- Depends on the read-side cleanup in `gzread.c` and write-side cleanup in `gzwrite.c`.

## Integration points
- This is the single high-level close API exposed to users of the `gz*` family.
- Correct mode tagging in `gzlib.c` is required so `gzclose()` chooses the right cleanup path.

## Risks
- The dispatch assumes `state->mode` integrity; corrupted or invalid handles can misroute cleanup, though mode constants are chosen partly as a lightweight integrity check.
- In `NO_GZCOMPRESS` builds, write support is absent and the behavior surface narrows accordingly.

## Test/build signals
- Link-time behavior is the point of this file: separating `gzclose()` reduces unnecessary pull-in of compression or decompression objects.
- Minimal tests should cover closing both read-mode and write-mode gzip streams and verifying the returned zlib status codes propagate unchanged.
