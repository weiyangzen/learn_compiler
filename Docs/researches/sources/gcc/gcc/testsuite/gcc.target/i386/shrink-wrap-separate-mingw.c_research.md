# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shrink-wrap-separate-mingw.c

## Purpose
This compile-only MinGW/Cygwin-specific test exercises shrink-wrapping on a function shape involving local stack data, `va_arg`, and nested control flow. It exists to keep backend prologue placement stable for this target family.

## Important APIs/Data Structures
The key structure is `_IFP`, which contains a pointer and a large local buffer. Global state is held in `__mingw_swformat_format`, `__mingw_swformat_arg`, and `__mingw_swformat_fc`. The important builtin API is `__builtin_va_arg`.

## Control Flow
`__mingw_swformat` checks `s->fp`, enters a loop on `__mingw_swformat_format`, and conditionally writes through a variadic double pointer when the format class is `'A'`. `__mingw_vswscanf` allocates `_IFP ifp` on the stack and forwards it, giving shrink-wrapping a nontrivial frame setup scenario.

## Dependencies
The test is standalone but target-restricted to `*-mingw*` and `*-cygwin*`. It relies on GCC's RTL shrink-wrap pass rather than on runtime behavior.

## Integration Points
This source integrates as a regression shape for the x86 Windows-family backend and its prologue/epilogue placement logic.

## Risks
Because the test has no final scan, its value is mostly in not crashing or miscompiling during compilation. The uninitialized local `_IFP ifp` is acceptable for compile-only purposes but would be unsafe as runtime code.

## Test/Build Signals
Success is simply that GCC compiles the file at `-O2` for MinGW/Cygwin targets.
