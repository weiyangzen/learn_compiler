# Research: sources/gcc/gcc/m2/mc-boot/GCmdArgs.h
## Purpose
This header declares the Modula-2 API for tokenizing command-line style strings.

## Important APIs/Data Structures
It declares `CmdArgs_GetArg` and `CmdArgs_Narg`. No public data structures are exposed.

## Control Flow
The header contains no executable logic.

## Dependencies
It includes `config.h`, `system.h`, and `stdbool.h`.

## Integration Points
`GCmdArgs.cc` implements the parser. Other generated modules can import this header to tokenize strings without depending on process-level argument modules.

## Risks
The API uses raw character buffers plus explicit high bounds, so callers must manage truncation and sizing manually.

## Test/Build Signals
The generated include-guard and `EXTERN` pattern are the only build signals. There are no inline tests or assertions.
