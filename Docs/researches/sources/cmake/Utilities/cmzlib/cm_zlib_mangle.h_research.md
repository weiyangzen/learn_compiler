# Research: sources/cmake/Utilities/cmzlib/cm_zlib_mangle.h

## Purpose
This header renames zlib public and selected internal symbols to a `cm_zlib_*` namespace so CMake can vendor zlib without colliding with another zlib instance linked into the same process.

## Important APIs/Data Structures
- Preprocessor remaps for public APIs such as `adler32`, `compress`, `crc32`, `deflate*`, `inflate*`, `gz*`, `zlibVersion`, and allocator helpers.
- Additional remaps for internal or non-`Z_PREFIX` names such as `_tr_*`, `_dist_code`, `_length_code`, `crc32_combine_gen*`, `crc32_combine_op`, `gz_error`, and `z_errmsg`.
- Conditional sections guarded by `Z_SOLO` and `_WIN32`.

## Control Flow
There is no runtime control flow. The file is pure macro indirection: including it before zlib declarations or definitions rewrites symbol spellings at compile time. Conditional blocks avoid remapping `compress`/`gz*` APIs in `Z_SOLO` builds and only remap `gzopen_w` on Windows.

## Dependencies
- Requires consistent inclusion across the vendored zlib build so declarations and definitions are mangled identically.
- Assumes zlib symbol names match the upstream set listed here.

## Integration Points
- Protects CMake's bundled zlib from ODR/linker collisions with system zlib or another embedded copy.
- Covers both exported APIs and selected internal names that upstream `Z_PREFIX` does not handle.

## Risks
- The list is manual; newly introduced upstream symbols can be missed and remain unmangled.
- Partial or inconsistent inclusion would create ABI mismatches between declarations, definitions, and callers.
- Internal-name remapping couples this header to upstream zlib implementation details, increasing maintenance cost during version bumps.

## Test/Build Signals
- Build signal is successful linkage of `cmzlib` without duplicate symbol conflicts.
- A practical integration check is linking CMake against another zlib provider and confirming both coexist.
- No direct tests are defined in this header.
