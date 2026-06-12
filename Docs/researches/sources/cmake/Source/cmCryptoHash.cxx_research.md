# Research: sources/cmake/Source/cmCryptoHash.cxx

## Purpose
Provides CMake's concrete cryptographic hashing implementation on top of `rhash`. It supports multiple digest algorithms and convenience helpers for strings, streams, files, and hex formatting.

## Important APIs/Data Structures
Key entry points are `cmCryptoHash::New`, `GetHashAlgoName`, `HashString`, `HashStream`, `HashFile`, `ByteHash*` variants, and the incremental `Initialize`/`Append`/`Finalize` API. The implementation stores an `rhash_context*` plus an algorithm id mapped from the `Algo` enum.

## Control Flow
Construction picks an `rhash` algorithm id and lazily initializes the shared library once. One-shot helpers reset the context, feed string or stream data, finalize to bytes, and optionally convert bytes to lowercase hex; stream hashing reads in fixed-size blocks and treats EOF as success while still finalizing on error paths.

## Dependencies
Built on bundled or system `rhash`, `cmsys::ifstream`, `KWIML` integer types for stream buffers, and `cm::make_unique`. Assertions enforce internal algorithm-table consistency when CMake builds against its vendored hash library.

## Integration Points
This utility is reused in areas that need stable content hashes, including custom-command depfile naming and C++ module usage hashing. It abstracts hash backend details away from higher-level CMake subsystems.

## Risks
The implementation reuses a mutable hashing context, so callers must respect the initialize/append/finalize sequencing. Algorithm support is stringly typed in `New`, and adding new digests requires updating both the enum mapping table and the reverse-name switch.

## Test/Build Signals
`static_assert(RHASH_HASH_COUNT == 10)` is a build-time guard against backend drift. Runtime behavior is easy to validate with golden hashes for strings/files and with failure cases such as unreadable files returning empty results.
