# Research: sources/gcc/gcc/m2/mc-boot/GPushBackInput.h

## Purpose
`GPushBackInput.h` declares the public pushback-input and diagnostic interface implemented by `GPushBackInput.cc`.

## Important APIs/Data Structures
The interface exposes file opening/closing, character retrieval and pushback, bulk string pushback for both static and dynamic strings, warning/error emission, and line/column/status queries. It relies on `FIO_File` and `DynamicStrings_String` from included runtime headers.

## Control Flow
There is no runtime logic here, but the API clearly models a single active input stream with mutable scanner state and side-effecting diagnostics.

## Dependencies
The header includes `GFIO.h` and `GDynamicStrings.h` in addition to the standard generated preamble.

## Integration Points
Lexer- or parser-style code can use the pushback routines, while build tools can query `GetExitStatus` to turn warnings into process exit status after processing completes.

## Risks
The contract is global rather than instance based, which is not obvious from the function signatures alone. Consumers also have to infer stack limits and diagnostic stream choices from the implementation.

## Test/Build Signals
Build-time validation is straightforward linkage against the implementation. Runtime tests should cover file opening, pushback ordering, and diagnostic formatting.
