# Research: sources/gcc/gcc/m2/gm2-libs/libc.def

## Purpose
Defines the main Modula-2 foreign-function surface for libc and related POSIX APIs used by the gm2 runtime and standard libraries.

## Important APIs/Data Structures
Exports broad function coverage: numeric conversion (`atof`, `strto*`), file and process I/O (`read`, `write`, `open`, `close`, `execv`), memory management (`malloc`, `free`, `realloc`), environment/process helpers, time functions, `setjmp`/`longjmp`, and formatted output. Important data structures are `time_t`, `tm`, `ptrToTM`, `timeb`, and `exitP`; imported machine-sized types come from `SYSTEM` (`CSIZE_T`, `CSSIZE_T`, `COFF_T`).

## Control Flow
The file is declarative. Its operational role is to map Modula-2 calls directly onto C ABI entry points while preserving enough type information for the compiler to generate correct calls.

## Dependencies
Depends on `SYSTEM` for size-compatible scalar and pointer types and on the host C library exposing the declared symbols with compatible signatures.

## Integration Points
This is a foundational bridge module. Higher-level gm2 libraries, runtime scaffolding, socket wrappers, terminal control, and process utilities all rely on these declarations rather than embedding C signatures repeatedly.

## Risks
The interface surface is large and ABI-sensitive; mistakes in imported sizes or calling conventions would cause silent corruption. Several declarations intentionally use raw `ADDRESS` values and C-like conventions, which shifts safety, ownership, and nullability checks to callers. Portability also depends on the host having GNU/POSIX-flavored fields like `tm_gmtoff` and `tm_zone`.

## Test/Build Signals
The primary build signal is successful compilation and linking of Modula-2 code that imports these routines. Useful runtime checks are smoke tests across memory allocation, file I/O, time conversion, environment access, and nonlocal jump behavior.
