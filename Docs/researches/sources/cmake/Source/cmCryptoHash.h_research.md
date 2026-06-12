# Research: sources/cmake/Source/cmCryptoHash.h

## Purpose
Declares CMake's hash utility class and its supported algorithms. The header presents both incremental and convenience hashing interfaces.

## Important APIs/Data Structures
The `Algo` enum lists the supported digests from MD5 through SHA3-512. Public APIs include factory creation via `New`, byte and hex hashing helpers for strings/streams/files, `GetHashAlgoName`, and the incremental `Initialize`/`Append`/`Finalize` methods.

## Control Flow
Typical use is either one-shot hashing with `HashString`/`HashFile` or stateful hashing by constructing `cmCryptoHash`, feeding data, and finalizing. Ownership of the underlying backend context is internal and cleaned up in the destructor.

## Dependencies
Uses standard containers and streams plus `cm::string_view`. The concrete backend type is hidden as a forward-declared `rhash_context` pointer.

## Integration Points
This header is shared by subsystems that need reproducible digests without depending directly on `rhash`. It is especially relevant to build graph, module, and file-transformation helpers.

## Risks
The class is non-copyable because it owns backend state; misuse by storing and reusing one instance across unrelated hash jobs can produce subtle mistakes. The string-based factory also means unsupported algorithm names fail only at runtime.

## Test/Build Signals
The surface is small and deterministic, so straightforward golden tests cover most behavior. ABI changes here would propagate broadly because many generator utilities include this header.
