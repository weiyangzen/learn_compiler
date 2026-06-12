# Research: sources/cmake/Utilities/cmzstd/lib/zdict.h

## Purpose
`zdict.h` is the public and static-only API contract for zstd dictionary training and dictionary finalization. It documents when dictionaries are useful, declares the stable helper APIs exposed to external callers, and conditionally exposes experimental static-linking-only training interfaces such as COVER, FASTCOVER, and legacy training parameters.

## Important APIs/data structures
- Stable/public API:
  - `ZDICT_trainFromBuffer()`
  - `ZDICT_finalizeDictionary()`
  - `ZDICT_getDictID()`
  - `ZDICT_getDictHeaderSize()`
  - `ZDICT_isError()`
  - `ZDICT_getErrorName()`
- Public parameter struct:
  - `ZDICT_params_t`: compression level, notification level, and optional explicit dictionary ID.
- Static-only/experimental section enabled by `ZDICT_STATIC_LINKING_ONLY`:
  - Constants `ZDICT_DICTSIZE_MIN` and deprecated `ZDICT_CONTENTSIZE_MIN`.
  - `ZDICT_cover_params_t`
  - `ZDICT_fastCover_params_t`
  - `ZDICT_legacy_params_t`
  - `ZDICT_trainFromBuffer_cover()`
  - `ZDICT_optimizeTrainFromBuffer_cover()`
  - `ZDICT_trainFromBuffer_fastCover()`
  - `ZDICT_optimizeTrainFromBuffer_fastCover()`
  - `ZDICT_trainFromBuffer_legacy()`
  - `ZDICT_addEntropyTablesFromBuffer()`
- Visibility macros:
  - `ZDICTLIB_API`, `ZDICTLIB_VISIBLE`, `ZDICTLIB_HIDDEN`, and `ZDICTLIB_STATIC_API`.

## Control flow
The header contains no executable control flow, but it defines how callers are expected to interact with the implementation. Typical use is:
1. Prepare concatenated samples and their size array.
2. Call `ZDICT_trainFromBuffer()` for the default FASTCOVER-backed trainer or one of the static-only advanced trainers.
3. On custom content workflows, call `ZDICT_finalizeDictionary()` to add zstd headers and entropy tables.
4. Inspect outputs with `ZDICT_getDictID()` or `ZDICT_getDictHeaderSize()`, and handle failures through `ZDICT_isError()` / `ZDICT_getErrorName()`.

The experimental section also defines the optimizer workflow contract: callers can supply partially filled parameter structs where zeros mean default or search ranges, and the implementation will overwrite them with selected values on success.

## Dependencies
- Standard `<stddef.h>` for `size_t`.
- Optional C++ interop through `extern "C"`.
- No direct implementation dependencies, but the static-only section is tightly coupled to the corresponding implementation files in `dictBuilder/`.

## Integration points
- `zdict.c` implements the stable API and some static-only helpers declared here.
- `cover.c` and `fastcover.c` implement the COVER/FASTCOVER experimental entry points and consume the parameter structs declared in this header.
- Internal headers such as `cover.h` include this file with `ZDICT_STATIC_LINKING_ONLY` enabled to reuse the advanced parameter types.
- External applications integrating zstd dictionary training rely on the symbol visibility macros and these declarations to link correctly across shared/static build modes.

## Risks
- The static-only section is explicitly experimental and not safe for dynamic-library ABI assumptions; callers using those declarations across shared-library boundaries risk breakage.
- Several fields use "0 means default" semantics, which is convenient but makes validation and user intent ambiguous if wrappers do not document defaults carefully.
- The header mixes long-form end-user documentation with ABI declarations; documentation drift can mislead users if implementation behavior changes without synchronized updates.
- Deprecated constants and legacy entry points remain present, increasing the surface area that downstream integrations may accidentally depend on.

## Test/build signals
- The visibility macros indicate this header must compile correctly across GCC/Clang, MSVC, MinGW, and DLL/static builds.
- The `ZDICT_STATIC_LINKING_ONLY` gating is a clear build signal: test coverage should include both public-only inclusion and static-only inclusion scenarios.
- The comments encode important behavioral contracts such as memory-usage expectations, default search behavior, and parameter bounds; integration tests can use those contracts to validate regressions in advanced trainers.
