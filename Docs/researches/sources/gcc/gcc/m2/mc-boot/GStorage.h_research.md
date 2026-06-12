# Research: sources/gcc/gcc/m2/mc-boot/GStorage.h

## Purpose
`GStorage.h` publishes the allocator ABI used by the generated runtime.

## Important APIs/Data Structures
The header declares allocation, deallocation, reallocation, and availability queries. Parameters are raw pointers plus explicit byte counts, matching the low-level nature of the backing allocator.

## Control Flow
There is no executable control flow here. The API indicates that allocation routines mutate pointer variables by reference.

## Dependencies
The only extra include beyond the common preamble is `GSYSTEM.h`.

## Integration Points
This header is consumed widely by runtime modules that need heap storage without depending directly on libc or a platform allocator.

## Risks
The contract is intentionally manual: callers are responsible for correct sizes, pointer ownership, and `NULL` handling. There is no typed allocation helper or destructor pairing encoded in the API.

## Test/Build Signals
As a declaration-only file, build-time validation is straightforward linkage with `GStorage.cc` and the system storage backend.
