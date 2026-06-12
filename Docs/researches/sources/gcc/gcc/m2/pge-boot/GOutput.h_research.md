# Research: sources/gcc/gcc/m2/pge-boot/GOutput.h

## Purpose
This header declares a small output-redirection layer for the bootstrap runtime. It supports writing either to a file/stdout or to an in-memory dynamic-string buffer.

## Important APIs/data structures
- `Output_Open` and `Output_Close` manage the active output target.
- `Output_Write`, `WriteString`, `WriteKey`, `WriteLn`, and `WriteCard` are the main write operations.
- `Output_KillWriteS` and `WriteS` bridge to `DynamicStrings_String`.
- `Output_StartBuffer` and `Output_EndBuffer` redirect output to an internal buffer and then return the accumulated contents.

## Control flow
Clients open an output target, emit text through the write functions, and optionally switch into buffered mode when they need to capture output as a string rather than send it directly to a file.

## Dependencies
- `GNameKey.h`
- `GDynamicStrings.h`

## Integration points
- Name-based output can use `WriteKey`.
- Numeric formatting code can use `WriteCard`.
- Tools that want deferred string assembly can use the buffer API instead of direct file output.

## Risks
- The header does not specify whether buffered mode captures every write API consistently.
- The file abstraction type is hidden in the implementation, so error-reporting capabilities are opaque at the interface level.

## Test/build signals
- The split between direct output and capture mode suggests tests should verify both paths for each write primitive.
- The header is small, but it fronts several other runtime modules (`FIO`, `DynamicStrings`, `NameKey`, `NumberIO`), so integration tests matter more than unit shape alone.
