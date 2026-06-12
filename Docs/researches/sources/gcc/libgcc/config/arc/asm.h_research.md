# Research: sources/gcc/libgcc/config/arc/asm.h

## Purpose
This tiny header defines assembly helper macros for ARC function symbols.

## Important APIs/Data Structures
The important macros are `FUNC(X)` for `.type X,@function` and `ENDFUNC(X)` for `.size X, .-X`.

## Control Flow
There is no runtime flow; it is a pure macro header.

## Dependencies
It depends on GNU assembler syntax for ARC.

## Integration Points
`adddf3.S` and `addsf3.S` use these macros to annotate exported soft-float helper symbols.

## Risks
Although simple, changing these macros would affect symbol typing/debug metadata for every ARC assembly file that includes them.

## Test/Build Signals
The signal is correctly typed function symbols in ARC assembly objects.
