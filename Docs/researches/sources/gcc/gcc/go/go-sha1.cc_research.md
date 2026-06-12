# Research: sources/gcc/gcc/go/go-sha1.cc

## Purpose
This file provides the GCC-backed implementation of the Go frontend's SHA-1 helper abstraction. It adapts GCC/libiberty-style SHA-1 routines to the `Go_sha1_helper` interface expected by the frontend.

## Important APIs/Data Structures
- `class Gcc_sha1_helper : public Go_sha1_helper`.
- State field `sha1_ctx *ctx_`.
- Methods: constructor initializing the context, destructor, `process_bytes`, and `finish`.
- Factory `go_create_sha1_helper()`.

## Control Flow
Construction allocates a `sha1_ctx` and initializes it with `sha1_init_ctx`. Callers stream bytes through `process_bytes`, which forwards to `sha1_process_bytes`. `finish` allocates an aligned local union buffer, finalizes into `checksum`, and returns the raw digest as a `std::string` of fixed `checksum_len`. Destruction releases the heap-allocated context.

## Dependencies
It depends on `go-sha1.h` for the abstract interface and `sha1.h` for the concrete GCC SHA-1 routines and context type.

## Integration Points
The returned helper is meant for use by the Go frontend proper wherever it needs a SHA-1 implementation without depending directly on GCC's lower-level hashing APIs.

## Risks
Ownership is manual: the context is heap-allocated and the interface returns raw pointers from the factory. Callers must delete the helper. The digest is returned as binary string data, so consumers must not assume text encoding.

## Test/Build Signals
Compile signals are minimal. Functional tests should hash known byte sequences and compare the returned binary digest against expected SHA-1 values. Lifetime tests should also exercise repeated update/finalize usage patterns if the frontend relies on them.
