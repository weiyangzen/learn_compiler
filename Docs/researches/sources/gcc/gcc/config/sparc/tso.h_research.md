# Research: sources/gcc/gcc/config/sparc/tso.h

## Purpose
This fragment selects Total Store Ordering as the default memory model for SPARC operating systems whose kernel sets `PSTATE.MM` accordingly. It is a one-policy override rather than a full target description.

## Important APIs/Data Structures
- `SUBTARGET_DEFAULT_MEMORY_MODEL` is undefined and reset to `SMM_TSO`.
- No local data structures or functions are introduced; the file exists to override a single macro consumed by the wider SPARC backend.

## Control Flow
There is no runtime control flow. The header is included by a higher-level target configuration, and from that point on any later code that queries `SUBTARGET_DEFAULT_MEMORY_MODEL` sees `SMM_TSO` instead of the base default.

## Dependencies
- Depends on the SPARC backend defining the memory-model enum or constants, including `SMM_TSO`.
- Relies on inclusion order: it only works if a previous definition of `SUBTARGET_DEFAULT_MEMORY_MODEL` can be replaced.

## Integration Points
- Integrates with the memory-model selection path in `sparc.h`, where the base file defaults to `SMM_DEFAULT` if no subtarget overrides it.
- Affects generated code for atomic or memory-order-sensitive operations by changing the backend’s default assumption about the platform memory model.

## Risks
- Because the file changes only a default, it can be easy to overlook during debugging; unexpected atomic codegen differences may trace back here.
- Inclusion-order mistakes would silently drop the override.

## Test/Build Signals
- Build signals come from atomic or memory-model tests: a target including this header should behave as if TSO is the default without requiring explicit user flags.
- There is little standalone surface area, so regressions would most likely appear as changed instruction sequences in backend tests rather than parse or link failures.
