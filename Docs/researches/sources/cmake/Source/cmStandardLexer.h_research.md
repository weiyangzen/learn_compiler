# Research: sources/cmake/Source/cmStandardLexer.h
## Purpose
Provides the portability and warning-control wrapper used around generated lexers in this part of CMake.

## Important APIs/Data Structures
There are no classes; the file defines platform feature macros such as `_POSIX_C_SOURCE`, disables selected compiler warnings, forces non-interactive flex settings (`YY_NEVER_INTERACTIVE`, `YY_NO_INPUT`, `YY_NO_UNPUT`), and typedefs `flex_int*_t` aliases from KWIML integer types.

## Control Flow
All behavior is in the preprocessor. The chosen code path depends on the host platform, compiler, and whether the translation unit is C or C++.

## Dependencies
Depends on platform macros, `cmsys/Configure.h`, `<io.h>` or `<unistd.h>` for `isatty`, optional `<malloc.h>` on QNX, and `<cm3p/kwiml/int.h>` for fixed-width integer typedefs.

## Integration Points
This header is meant to be included before generated lexer code so that the generated source sees the right portability macros and type aliases.

## Risks
Changing feature-test macros can subtly affect system header behavior, especially on BSD, macOS, Solaris, or older glibc environments. The broad warning suppressions also reduce diagnostic signal from generated or adjacent code.

## Test/Build Signals
This file is purely a build-time shim. The strongest signal is successful lexer compilation across the supported host/compiler matrix.
