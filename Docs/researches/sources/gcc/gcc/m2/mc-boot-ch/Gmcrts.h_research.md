# Research: sources/gcc/gcc/m2/mc-boot-ch/Gmcrts.h
## Purpose
This header publishes the C ABI for the runtime exception helpers implemented in `Gmcrts.c`.

## Important APIs/Data Structures
It declares `CaseException(const char *s, unsigned int high, unsigned int lineno)` and `ReturnException(const char *s, unsigned int high, unsigned int lineno)`. There are no data structures.

## Control Flow
There is no executable control flow in the header; it only wraps declarations with include guards and `extern "C"`.

## Dependencies
The header is self-contained aside from normal preprocessing and C/C++ linkage support.

## Integration Points
Generated Modula-2 code can include this header to call the runtime failure helpers without depending on the implementation file directly.

## Risks
The commented-out `throw` declaration shows that `_throw` in the implementation is intentionally not part of the published interface. Any code that wants `_throw` must redeclare it manually or use another header.

## Test/Build Signals
The include guard `MCRTS_H` and `extern "C"` wrapper are the main build signals. There are no inline checks or compile-time assertions.
