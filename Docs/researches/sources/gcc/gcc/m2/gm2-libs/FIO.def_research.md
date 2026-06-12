# Research: sources/gcc/gcc/m2/gm2-libs/FIO.def

## Purpose

Buffered file I/O facade over numeric file handles, with standard streams, sequential character/string helpers, random-access positioning, and C-style entry points for callers that pass raw addresses.

## Important APIs/Data Structures

- `File = CARDINAL` is the abstracted file-handle type exposed to callers.
- `StdIn`, `StdOut`, and `StdErr` publish runtime-initialized handles for the standard Unix streams.
- `OpenToRead`, `OpenToWrite`, and `OpenForRandom` create buffered file handles for sequential or random-access usage.
- `ReadChar`, `ReadString`, `ReadAny`, and `ReadNBytes` cover character, string, buffered-byte-array, and direct bulk reads.
- `WriteChar`, `WriteString`, `WriteLine`, `WriteAny`, and `WriteNBytes` provide the symmetric write surface.
- `EOF`, `EOLN`, `WasEOLN`, `IsError`, `IsNoError`, and `IsActive` are state predicates for safe loop and error handling.
- `SetPositionFromBeginning`, `SetPositionFromEnd`, and `FindPosition` expose random-access cursor control.
- `GetUnixFileDescriptor`, `GetFileName`, `getFileName`, `getFileNameLength`, and `FlushOutErr` bridge the buffered handle back to process-level I/O context.

## Control Flow

The public lifecycle is `OpenToRead`/`OpenToWrite`/`OpenForRandom` -> buffered reads or writes -> optional `FlushBuffer`/position updates -> `Close`. Predicate calls such as `IsNoError`, `EOF`, `EOLN`, and `WasEOLN` are intended to gate read loops, while `UnReadChar` supports one-character pushback after a successful read.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS, BYTE ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- The `File` handle is only a `CARDINAL`, so misuse across inactive or already-closed handles is not prevented by the type system.
- The interface mixes buffered operations (`ReadAny`, `WriteAny`) with direct bulk I/O (`ReadNBytes`, `WriteNBytes`), which makes flush and position coherence a likely implementation hazard.
- The lowercase `exists`/`openToRead`/`openToWrite`/`openForRandom` entry points accept raw `ADDRESS` plus length pairs, so callers can pass invalid memory.

## Test/Build Signals

The interface exposes Unix-oriented concepts directly: `StdIn`/`StdOut`/`StdErr`, `GetUnixFileDescriptor`, and raw `ADDRESS`/`BYTE` buffers. That suggests platform bindings and runtime coverage should focus on descriptor validity, buffering boundaries, seek behavior, and close/error propagation.
