# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/hardware_cputhreads.c

## Purpose
Exposes the number of CPU threads or cores through liblzma’s public API.

## Important APIs/Data Structures
- `lzma_cputhreads()`: public wrapper returning `tuklib_cpucores()`.
- Linux symbol-version aliases under `HAVE_SYMBOL_VERSIONS_LINUX` for compatibility with older patched distributions.

## Control Flow
The runtime path is trivial: call `tuklib_cpucores()` and return its result. The only nontrivial logic is compile-time symbol aliasing so binaries linked against certain older `XZ_5.2.2` symbol names remain compatible.

## Dependencies
Depends on `common.h` and `tuklib_cpucores.h`.

## Integration Points
Higher-level multi-threaded encoder/decoder configuration can query this helper to derive default thread counts without depending on tuklib symbol visibility directly.

## Risks
Behavior is delegated completely to tuklib, so platform-detection mistakes live below this wrapper. The Linux symbol-version section is ABI-sensitive and must stay aligned with distribution compatibility needs.

## Test/Build Signals
The file’s main signals are ABI/build-oriented: successful symbol versioning on Linux and correct linkage against tuklib.
