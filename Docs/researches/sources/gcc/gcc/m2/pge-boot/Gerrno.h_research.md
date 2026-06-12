# Research: sources/gcc/gcc/m2/pge-boot/Gerrno.h

## Purpose
This header declares the minimal errno access API for gm2 code. It exists to expose the current host error number without requiring direct libc headers in Modula-2-facing code.

## Important APIs/Data Structures
The only export is `errno_geterrno(void)`. No data structures or helper enums are defined.

## Control Flow
The expected use is immediate post-call inspection after a failing wrapper or syscall bridge. There is no mutation or lifecycle API.

## Dependencies
The header depends on `stdbool.h` and the standard gm2 linkage boilerplate. It does not expose any host errno constants itself.

## Integration Points
This header pairs with `Gerrno.cc` and complements wrappers such as those in `Glibc.cc`, which may set `errno` on failure. It gives gm2 code a narrow read-only view of that state.

## Risks
Without accompanying errno constant definitions or message translation, the raw integer is only useful to callers that already know host errno semantics. The API also does not indicate how long the value remains meaningful.

## Test/Build Signals
Build validation is minimal. Runtime tests should confirm the accessor sees the same errno value produced by a preceding failing libc wrapper.
