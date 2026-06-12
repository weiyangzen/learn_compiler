# Research: sources/ccache/src/ccache/hash.hpp
## Purpose
Declares the reusable hash state wrapper that normalizes how ccache builds digests from bytes, strings, numbers, paths, and files.

## Important APIs/Data Structures
- `using Digest = std::array<uint8_t, 20>;`
- Debugging via `enable_debug`.
- Overloads for `hash` on spans, strings, paths, and integers.
- File helpers `hash_file` and `hash_fd`.

## Control Flow
- Inline overloads funnel common string/path types into the span-based implementation.

## Dependencies
- Depends on BLAKE3, filesystem/path utilities, `tl::expected`, and standard containers/string types.

## Integration Points
- Serves as the primitive used across cache-entry naming, file hashing, manifest keys, and command-output hashing.

## Risks
- `Digest` is 20 bytes rather than the full BLAKE3 output, so any persisted data or interoperability assumes this truncated/internal digest size.

## Test/Build Signals
- The header comments define important invariants around delimiters and debug logging that downstream tests should preserve.
