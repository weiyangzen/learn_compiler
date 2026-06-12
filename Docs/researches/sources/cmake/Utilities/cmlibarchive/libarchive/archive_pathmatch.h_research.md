# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_pathmatch.h

## Purpose
Declares the internal pathname-matching API and the flag bits that control anchor behavior.

## Important APIs/data structures
- `PATHMATCH_NO_ANCHOR_START` and `PATHMATCH_NO_ANCHOR_END` flags.
- Prototypes for `__archive_pathmatch` and `__archive_pathmatch_w`.
- Convenience macros `archive_pathmatch` and `archive_pathmatch_w` that alias the internal symbol names.
- Internal-use guard requiring a libarchive build or test configuration.

## Control flow
The header itself has no runtime logic. It defines the contract that callers like `archive_match.c` use to select anchored or unanchored pathname comparisons.

## Dependencies
- Depends on `wchar_t` visibility from platform includes and on `archive_platform.h` already having configured the build.

## Integration points
This header is the boundary between the reusable path-matching engine and internal clients that need tar-like glob behavior.

## Risks
The comments note that `^` and `$` only become special when callers opt into the related flags, which is easy to misuse. As a private header, any external dependency on these macros would lock callers to internal semantics.

## Test/build signals
Compilation and matcher tests in `archive_pathmatch.c` are the main signals. The internal-use guard also helps catch accidental external inclusion during builds.

