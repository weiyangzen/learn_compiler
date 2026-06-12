# Research: sources/gcc/gcc/m2/mc-boot/GStrIO.h

## Purpose
`GStrIO.h` declares the runtime’s basic string input/output interface.

## Important APIs/Data Structures
The API is intentionally small: `StrIO_WriteLn`, `StrIO_ReadString`, and `StrIO_WriteString`.

## Control Flow
There is no logic in the header. The contract suggests a line-based input routine paired with character-stream output helpers layered above `StdIO`.

## Dependencies
This header adds no extra module includes beyond the generated preamble.

## Integration Points
Numeric I/O, diagnostics, and any translated code using simple terminal-style string reads and writes depend on this interface.

## Risks
The declarations do not expose editing semantics, buffer truncation behavior, or the terminal-detection policy used by the implementation.

## Test/Build Signals
This is a declaration-only file. Linkage with `GStrIO.cc` and behavioral runtime tests are the main validation points.
