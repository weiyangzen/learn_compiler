# Research: sources/gcc/gcc/config/i386/sym-mingw32.cc

## Purpose
This tiny translation unit defines one unmangled symbol, `HOST_EXTRA_OBJS_SYMBOL`, used by the MinGW UTF-8 host build path. Its job is to force a predictable linker-visible anchor symbol into an object file.

## Important APIs/Data Structures
The only declared object is `char HOST_EXTRA_OBJS_SYMBOL asm ("HOST_EXTRA_OBJS_SYMBOL");`. The explicit `asm` label suppresses C++ name mangling so the linker always sees the exact symbol name.

## Control Flow
There is no control flow. Merely linking this object into the host binary creates the requested symbol.

## Dependencies
The file depends on GCC/gnu++ support for `asm("symbol")` on declarations. Its wider use is driven by the build rules in `sources/gcc/gcc/config/i386/x-mingw32-utf8`, which reference both this source file and the symbol name.

## Integration Points
The build fragment `x-mingw32-utf8` mentions `sym-mingw32.o` and passes linker options that mark `HOST_EXTRA_OBJS_SYMBOL` as undefined, ensuring the extra object is retained. This file therefore integrates with build-system logic rather than compiler backend logic.

## Risks
The implementation is simple, but the integration is brittle if the symbol name changes in one place but not the build scripts. Because the mechanism relies on exact linker symbol spelling, any accidental mangling or rename would break the host-extra-object retention path.

## Test/Build Signals
The clearest signal is the direct reference from `x-mingw32-utf8`, including linker flags that mention `HOST_EXTRA_OBJS_SYMBOL`. Validation is therefore a build/link concern: the object must be compiled and the final host link must retain the companion UTF-8 resource object.
