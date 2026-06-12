# Research: sources/cmake/Utilities/cmlibrhash/librhash/ustd.h

## Purpose
`ustd.h` is a portability shim that normalizes fixed-width integer type availability for the vendored LibRHash sources inside CMake.

## Important APIs/Data Structures
- Includes `cmsys/Configure.h` and `cm3p/kwiml/int.h`.
- Maps `int8_t`/`uint8_t` through `int64_t`/`uint64_t` to KWIML-provided typedefs when the native names are unavailable.
- Includes `<stddef.h>` for `size_t`.

## Control Flow
- There is no runtime control flow; the file is purely preprocessor-driven.
- The active path is the KWIML-backed branch. The older compiler-specific fallback block is preserved under `#if 0` and is inactive in this vendored copy.

## Dependencies
- Depends on CMake's bundled `cmsys` and `kwiml` headers rather than system `<stdint.h>` directly.
- Uses an MSVC warning push to reduce noise around third-party includes.

## Integration Points
- This header is included early by LibRHash sources so they can use portable integer names without depending on platform C library details.
- It is especially important in bootstrap or nonstandard compiler environments where system headers may not expose C99 integer typedefs cleanly.

## Risks
- Any mismatch between KWIML's advertised capabilities and the consuming compiler could ripple into every hash implementation.
- Because the legacy fallback block is disabled, builds are fully committed to the CMake-provided portability stack.

## Test/Build Signals
- This header's main signal is successful cross-toolchain compilation rather than runtime tests.
- It is a build integration point between third-party LibRHash code and CMake's portability infrastructure.
