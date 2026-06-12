# Research: sources/gcc/gcc/m2/pge-boot/Gabort.cc

## Purpose
This file provides a GCC-style `fancy_abort` routine for bootstrap builds. It is a small diagnostic helper used to terminate the process with source-location information.

## Important APIs/Data Structures
The only symbol is `fancy_abort(const char *filename, int line, const char *func)`. There is no state, no custom struct, and no wrapper layer.

## Control Flow
The function prints a formatted error message to `stderr` and then exits the process with status `1`. There is no recovery path and no delegation to the standard `abort()` signal behavior.

## Dependencies
It includes `config.h` and `system.h`, then relies on `fprintf`, `stderr`, and `exit` from the host environment. No gm2-specific helpers are used.

## Integration Points
This routine exists to satisfy callers that expect the GCC `fancy_abort` symbol shape. It is effectively a compatibility shim for bootstrap or generated code that wants uniform fatal diagnostics.

## Risks
The function exits rather than generating a core-dumping abort signal, which may reduce postmortem debugging value compared with true `abort()`. Its output format also concatenates `func` directly after the line number, so callers must ensure any desired separator is already part of the function string.

## Test/Build Signals
Validation is straightforward: confirm the symbol links and emits the expected diagnostic string before terminating. Because it exits the process, tests need subprocess isolation.
