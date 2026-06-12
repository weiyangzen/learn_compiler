# Research: sources/gcc/gcc/m2/pge-boot/GStrIO.h

## Purpose
This header defines the public string I/O helpers layered over gm2 character streams. It is the API contract for writing strings, writing line endings, and reading edited input strings.

## Important APIs/Data Structures
The declarations are limited to `StrIO_WriteLn`, `StrIO_ReadString`, and `StrIO_WriteString`. No custom types are exported.

## Control Flow
The interface implies line-based interaction: `ReadString` fills a caller-owned buffer, `WriteString` emits bytes until NUL, and `WriteLn` terminates the current line. All state and editing semantics live in the implementation.

## Dependencies
The header only requires `stdbool.h` and the gm2 linkage macros. It is intentionally lightweight for broad inclusion.

## Integration Points
Consumers use this module on top of `StdIO` rather than binding directly to terminal or file descriptors. That lets redirected `StdIO` handlers automatically change `StrIO` behavior.

## Risks
The contract does not advertise the implementation’s control-character editing behavior or the current `IsATTY` caveat. Like many bootstrap APIs here, it uses explicit caller buffers and therefore depends on correct sizing by the caller.

## Test/Build Signals
Basic validation should ensure the symbols remain linkable and that `ReadString`/`WriteString` behave correctly with bounded storage. Integration tests should run with both default and redirected `StdIO` handlers.
