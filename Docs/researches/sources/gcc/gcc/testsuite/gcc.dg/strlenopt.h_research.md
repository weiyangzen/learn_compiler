# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt.h

## Purpose
Provides the shared test header for the `strlenopt-*` cases. It replaces selected libc declarations with small builtin-oriented declarations and, under `FORTIFY_SOURCE`, inline wrappers that force GCC to reason about checked builtins instead of system headers.

## Important APIs/Data Structures
Exports minimal declarations for `abort`, allocation routines, and core string APIs, then conditionally defines inline Fortify wrappers for `memcpy`, `memmove`, `strcpy`, `strcat`, `mempcpy`, and `stpcpy`. The main data concept is GCC object-size knowledge exposed through `bos`/`bos0` macros and `__builtin_object_size`.

## Control Flow
The translation unit is organized as helper-style test functions such as `defined, __attribute__` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives.

## Risks
The header is a shared foundation, so mistakes here would invalidate many tests at once by changing prototypes, inline wrapper semantics, or object-size routing. The key risk is skewing the tests away from builtin behavior and toward an accidental host-header approximation.

## Test/Build Signals
`dg-do` mode is `header/support`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
