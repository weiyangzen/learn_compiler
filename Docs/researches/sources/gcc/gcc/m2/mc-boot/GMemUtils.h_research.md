# Research: sources/gcc/gcc/m2/mc-boot/GMemUtils.h

## Purpose
`GMemUtils.h` declares the tiny memory utility surface exposed by `GMemUtils.cc`.

## Important APIs/Data Structures
The public API is just `MemUtils_MemCopy` and `MemUtils_MemZero`. No structs or opaque handles are introduced beyond the shared generated `PROC` support.

## Control Flow
The header itself has no logic. Its role in control flow is to let translated Modula-2 code call memory primitives through a stable runtime ABI rather than direct libc functions.

## Dependencies
It includes the generated runtime preamble and `GSYSTEM.h`, but no additional runtime modules.

## Integration Points
Any generated code or helper module that needs raw block copies or zeroing can include this header. Because the parameters are all raw pointers plus lengths, the interface is intentionally close to C memory routines.

## Risks
The API carries no aliasing, overlap, or alignment guarantees in the type system. Callers have to know the underlying implementation semantics, especially because `MemCopy` does not promise `memmove` behavior.

## Test/Build Signals
This is a simple auto-generated declaration header with an include guard. Build validation mainly comes from successful linkage against `GMemUtils.cc`.
