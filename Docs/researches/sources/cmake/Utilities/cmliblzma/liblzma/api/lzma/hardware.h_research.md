# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/hardware.h

## Purpose
This header exposes lightweight hardware introspection so applications can make resource decisions before using liblzma. It focuses on memory sizing and concurrency sizing rather than compression logic.

## Important APIs/data structures
There are only two exported functions: `lzma_physmem()` returns total physical RAM in bytes, and `lzma_cputhreads()` returns the available hardware thread or core count.

## Control flow
There is no stateful API. Callers query these values before choosing memory limits, preset sizes, or thread counts. The comments explicitly frame these as advisory signals for application policy, not hard guarantees from the library.

## Dependencies
The file depends only on the common public API scaffolding from `lzma.h`. Its implementation, not shown here, is expected to use OS-specific probing.

## Integration points
`container.h` documentation directly suggests using hardware information to pick `lzma_mt` limits and thread counts. These helpers therefore sit at the boundary between liblzma internals and application-level scheduling/resource policy.

## Risks
The functions may return zero when detection fails, so callers must handle “unknown” cleanly. The comments also warn that some implementations may temporarily open file descriptors or load shared libraries, which matters in tightly controlled runtimes.

## Test/build signals
Build coverage should include platforms where probing APIs differ widely. Runtime checks should validate that failure returns zero rather than crashing and that callers do not assume nonzero availability.
