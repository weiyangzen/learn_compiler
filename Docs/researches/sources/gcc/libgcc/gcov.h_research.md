# Research: sources/gcc/libgcc/gcov.h

## Purpose
`gcov.h` declares the public-ish libgcc/libgcov interfaces for resetting coverage counters, dumping profile data, and streaming gcov information out through callbacks. It is a lightweight contract header rather than an implementation file.

## Important APIs/data structures
- Opaque forward declaration: `struct gcov_info`.
- Counter/file APIs: `__gcov_reset()` and `__gcov_dump()`.
- Streaming API: `__gcov_info_to_gcda(...)`.
- Filename encoding API: `__gcov_filename_to_gcfn(...)`.

## Control flow
- The header contains no executable logic.
- The documented callback protocol for `__gcov_info_to_gcda` is important: filename callback once, then repeated chunk callbacks using user-supplied allocation and opaque argument forwarding.

## Dependencies
- Depends on a matching implementation elsewhere in the gcov/libgcov runtime.
- Consumers need the real `struct gcov_info` definition only if they inspect objects directly; this header avoids exposing it.

## Integration points
- Used by runtimes, tools, or applications that want to trigger coverage dumps programmatically or serialize gcov data without filesystem writes.
- The callback-oriented APIs integrate with `gcov-tool` streaming workflows, especially the `gcfn` filename side channel.

## Risks
- Because `gcov_info` is opaque here, callers must obey the callback contract exactly; misuse will fail at runtime rather than compile time.
- Streaming APIs can be easy to misuse if the allocation callback returns short-lived memory or if chunk consumers assume a single buffer.

## Test/build signals
- Header validity is mostly compilation of dependents.
- Integration testing should verify reset/dump behavior and round-trip streaming into tools that consume gcda/gcfn streams.
- Mismatches usually show up as profile corruption or tooling incompatibility rather than header-level failures.
