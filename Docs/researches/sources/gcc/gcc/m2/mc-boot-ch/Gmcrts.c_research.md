# Research: sources/gcc/gcc/m2/mc-boot-ch/Gmcrts.c
## Purpose
This file implements hard-fail runtime support for missing `CASE` selections, missing function returns, and a generic `_throw` path.

## Important APIs/Data Structures
The substantive APIs are `CaseException`, `ReturnException`, and `_throw`. There are no custom data structures.

## Control Flow
Each function formats a fixed diagnostic to `stderr` and then terminates the process via `_exit(1)`. There is no recovery path and no interaction with higher-level exception machinery.

## Dependencies
It includes `config.h` and `system.h`, and uses `fprintf`, `stderr`, and `_exit`.

## Integration Points
`Gmcrts.h` publishes the case/return APIs for callers generated from Modula-2 code. This file is part of the runtime error path when static analysis cannot prove control-flow completeness.

## Risks
Diagnostics are minimal and bypass normal cleanup because `_exit` is used instead of `exit`. `_throw` is especially blunt: it only prints the integer argument and exits, so it is not a general exception transport.

## Test/Build Signals
The file is tiny and runtime-oriented. The main build signal is successful compilation in both C and C++ linkage contexts via `extern "C"`.
