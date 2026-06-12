# Research: sources/cmake/Utilities/cmzstd/lib/decompress/zstd_ddict.h

## Purpose

This header exposes the internal decompression-dictionary helpers that are not already declared in `zstd.h`. Its role is small but important: it gives decompression internals access to the raw dictionary bytes, dictionary size, and the function that copies prepared dictionary parameters into a live decompression context.

## Important APIs/Data Structures

- The header relies on the public `ZSTD_DDict` opaque type from `zstd.h`; it does not define the struct layout itself.
- `const void* ZSTD_DDict_dictContent(const ZSTD_DDict* ddict)` returns the pointer to the retained dictionary bytes.
- `size_t ZSTD_DDict_dictSize(const ZSTD_DDict* ddict)` returns the retained byte length.
- `void ZSTD_copyDDictParameters(ZSTD_DCtx* dctx, const ZSTD_DDict* ddict)` transfers dictionary-derived settings into a decompression context.
- The comments enumerate the related lifecycle functions already declared elsewhere in `zstd.h`, making clear that this header supplements rather than replaces the public dictionary API.

## Control Flow

- There is no executable control flow in this header. Its functional role is to declare helpers consumed by decompression implementation files.
- Typical use is: construct or obtain a `ZSTD_DDict` through the broader API, use `ZSTD_copyDDictParameters()` during decompression-context setup, and optionally inspect `dictContent` or `dictSize` when window/prefix management needs the raw backing dictionary.

## Dependencies

- `zstd_deps.h` provides shared low-level types such as `size_t`.
- `zstd.h` provides `ZSTD_DDict`, `ZSTD_DCtx`, and the public dictionary API surface referenced in the comments.

## Integration Points

- This header is tightly coupled to `zstd_ddict.c`, which provides the implementations.
- It is also coupled to decompression internals that need dictionary metadata without exposing the full private struct definition broadly.
- The comment block acts as an interface map, pointing maintainers to the related dictionary APIs published through `zstd.h`.

## Risks

- The main risk is header/implementation drift. Since this file declares internal helpers rather than public stable APIs, any mismatch with `zstd_ddict.c` or `zstd.h` would surface as build breaks or subtle integration errors.
- Because the struct layout stays opaque here, callers must not assume anything beyond the declared accessors; any code bypassing that discipline would be fragile.
- `ZSTD_copyDDictParameters()` mutates a `ZSTD_DCtx`, so its declaration must stay synchronized with the actual decompression-context type and semantics defined elsewhere.

## Test/Build Signals

- Build validation is primarily compile-time: the header must stay consistent with `zstd.h` and `zstd_ddict.c`.
- The presence of only declarations means behavioral coverage comes indirectly from decompression tests that exercise prepared dictionaries and context setup.
- Since the header is protected by a conventional include guard and includes only two local headers, integration breakage is likely to appear quickly during normal zstd compilation.
