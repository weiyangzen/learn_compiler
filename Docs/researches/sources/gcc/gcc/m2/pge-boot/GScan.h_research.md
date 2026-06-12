# Research: sources/gcc/gcc/m2/pge-boot/GScan.h

## Purpose
This header declares a primitive scanner API for reading source symbols from an input file. It is a higher-level token fetch interface than the lower-level character/token helpers seen elsewhere in `pge-boot`.

## Important APIs/Data Structures
The public surface is `Scan_OpenSource`, `Scan_CloseSource`, `Scan_GetNextSymbol`, `Scan_WriteError`, `Scan_TerminateOnError`, and `Scan_DefineComments`. There are no exposed structs; configuration is passed by strings and booleans.

## Control Flow
The intended flow is open a source, optionally define comment syntax, fetch symbols repeatedly, and then close the source. `Scan_WriteError` and `Scan_TerminateOnError` imply the scanner can either accumulate/report errors or force process termination after reporting.

## Dependencies
The header includes `config.h`, `system.h`, and `stdbool.h`, and follows the standard generated gm2 header pattern. No implementation file is present in the allowed subset.

## Integration Points
The interface looks suitable for bootstrap parser components that want symbol-sized chunks rather than raw bytes. Comment syntax is injected at runtime, which suggests reuse across different source formats or grammars.

## Risks
Because no implementation is present here, behavior such as symbol boundaries, ownership of returned buffers, and error persistence must be inferred rather than verified. The API depends on caller-provided fixed buffers, so truncation and sizing mistakes are likely operational concerns.

## Test/Build Signals
Build-time confidence comes only from declaration consistency. Meaningful validation would require link coverage against the missing implementation and scanner-driven tests with comment and error cases.
