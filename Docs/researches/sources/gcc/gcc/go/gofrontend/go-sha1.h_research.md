# Research: sources/gcc/gcc/go/gofrontend/go-sha1.h

## Purpose
- `go-sha1.h` defines the frontend-facing abstraction for SHA-1 computation. The Go frontend needs checksums, but GCC backends may already have different hashing implementations, so this header keeps the frontend portable across backend environments.

## Important APIs/Data Structures
- `class Go_sha1_helper` is a pure virtual interface with `process_bytes(const void* buffer, size_t len)` for incremental updates and `finish()` for final digest extraction.
- `static const int checksum_len = 20` documents the expected SHA-1 digest size in bytes.
- `go_create_sha1_helper()` is the backend-supplied factory that allocates a concrete helper instance.

## Control Flow
- Frontend code requests a helper via `go_create_sha1_helper()`.
- The caller feeds input chunks through `process_bytes`.
- The caller completes the digest with `finish()` and is responsible for deleting the helper object afterward.

## Dependencies
- The header includes `go-system.h` for core runtime and standard-library support.
- It depends on the backend to provide a concrete subclass and the factory function implementation.

## Integration Points
- Any frontend feature that needs stable content hashing, such as export data fingerprints or debug/optimization trace keys, can use this interface without embedding a specific SHA-1 library dependency.
- The factory boundary makes this header part of the frontend/backend integration ABI.

## Risks
- Ownership is manual: the factory returns a raw pointer and the comment explicitly assigns deletion to the caller.
- The interface does not define the exact return encoding of `finish()` beyond yielding a `std::string`, so callers and backend implementations must agree on whether that string is raw bytes, hex text, or another representation.
- Because SHA-1 is abstracted rather than implemented here, frontend behavior can differ subtly if backend implementations vary in encoding or lifecycle semantics.

## Test/Build Signals
- Link-time failure of `go_create_sha1_helper` would immediately expose a missing backend implementation.
- Any concrete helper must satisfy the pure virtual interface, so compile-time checks are strong for subclass completeness.
- Runtime validation should include known-answer digests and confirmation that `checksum_len` matches the `finish()` contract expected by callers.
