# Research: sources/gcc/gcc/m2/gm2-gcc/m2configure.h

## Purpose
`m2configure.h` is the C/C++ header for the GM2 configuration bridge. It exposes the same two configuration query functions implemented in `m2configure.cc`.

## Important APIs/Data Structures
- Declarations: `m2configure_FullPathCPP(void)` and `m2configure_TargetIEEEQuadDefault(void)`.
- Includes `input.h`, which suggests some downstream users expect GCC input-related types/macros to be available nearby.
- Uses the standard `EXTERN` linkage macro pattern.

## Control Flow
No local behavior. The header simply exposes configuration queries to bridge callers.

## Dependencies
- Depends on GCC/GM2 build headers and on `m2configure.cc` for symbol definitions.

## Integration Points
- Shared by bridge code that needs configuration-derived values without going through the Modula-2 declaration module.

## Risks
- The broad include of `input.h` increases transitive dependency surface for callers.
- ABI/header drift would directly affect configuration consumers.

## Test/Build Signals
- Primary signal is successful compilation and linkage of dependent bridge files.
- Functional validation occurs through the implementation and its callers, not in the header.
