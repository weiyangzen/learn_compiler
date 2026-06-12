# Research: sources/gcc/gcc/m2/pge-boot/GStdIO.h

## Purpose
This header defines the abstract character I/O interface used by gm2 libraries. It formalizes handler types and the stack-based redirection API implemented in `GStdIO.cc`.

## Important APIs/Data Structures
The core data structures are `StdIO_ProcWrite_p` and `StdIO_ProcRead_p`, each wrapping a function pointer. The exported API consists of generic `StdIO_Read` and `StdIO_Write` plus push, pop, and current-handler accessors for both input and output.

## Control Flow
The contract implies callers either use `StdIO_Read`/`StdIO_Write` directly or temporarily override behavior by pushing handler wrappers and later popping them. The header does not expose the stack implementation, only the handler protocol.

## Dependencies
It depends on `stdbool.h` and the common gm2 `PROC` support pattern. The definitions are C-compatible and wrapped for C++ linkage.

## Integration Points
Modules such as `StrIO` consume this interface rather than calling terminal or file I/O directly. Because handler wrappers are structs rather than raw function pointers, generated Modula-2 code can pass them around uniformly with other `PROC`-like abstractions.

## Risks
The API does not communicate stack depth limits, initialization requirements, or fatal failure behavior; those are implementation details in `GStdIO.cc`. Callers also need to preserve handler wrapper lifetime and shape exactly, or dispatch will jump through invalid pointers.

## Test/Build Signals
Header-level validation is mostly ABI stability of the wrapper structs and exported names. End-to-end tests should include round-tripping custom handlers through push/pop sequences.
