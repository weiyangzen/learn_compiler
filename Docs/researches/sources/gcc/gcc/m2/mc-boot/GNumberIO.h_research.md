# Research: sources/gcc/gcc/m2/mc-boot/GNumberIO.h

## Purpose
`GNumberIO.h` exposes the number formatting and parsing ABI implemented in `GNumberIO.cc`.

## Important APIs/Data Structures
The header declares decimal, hexadecimal, octal, and binary `Read*`, `Write*`, `*ToStr`, and `StrTo*` routines for `unsigned int` and `int`. There are no public structs beyond the shared generated `PROC` support.

## Control Flow
No executable flow exists in the header. At the API level it separates input/output operations from pure conversion operations, which lets callers choose between interactive text I/O and buffer-local formatting.

## Dependencies
Unlike some other generated headers, this one only needs the base runtime scaffolding and does not import additional module interfaces.

## Integration Points
Consumers include parser-like utilities, diagnostic emitters, and translated Modula-2 standard library code. The buffer-oriented routines are especially relevant to runtime modules that need to stay independent of file descriptors.

## Risks
The declarations expose only `unsigned int` and `int`, so wider integer support must exist elsewhere. The interface also says nothing about overflow handling, accepted input syntax, or destination buffer sizing, leaving those semantics to the implementation.

## Test/Build Signals
Successful linkage against `GNumberIO.cc` is the primary build signal. Runtime coverage should verify both the I/O wrappers and the pure conversion routines.
