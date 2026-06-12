# Research: sources/gcc/gcc/testsuite/gcc.dg/format/c99-printf-3.c

## Purpose
This `gcc.dg/format` regression targets C99 `printf` conformance and undefined-behavior matrix. The file is a compile-only diagnostic matrix designed to keep GCC's format parser, attribute handling, and caret rendering stable across front-end changes.

## Important APIs/Data Structures
Extern or forward-declared APIs: `fprintf`, `printf`, `fprintf_unlocked`, `printf_unlocked`, `sprintf`, `snprintf`, `vfprintf`, `vprintf`, `vsprintf`, `vsnprintf`. Included headers: `"format.h"`.

## Control Flow
The file's runtime structure is usually a single parameterized test function such as none containing a long matrix of library-style calls. Real control flow is deliberately shallow; the compiler's format parser, type checker, and diagnostic renderer do the substantive work.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness to honor inline `dg-*` directives. Important build flags: `"-std=iso9899:1999 -pedantic -Wformat"`. Direct source dependencies include `"format.h"`. Most C format tests rely on the local `format.h` shim instead of system headers so type widths and attribute spellings stay deterministic.

## Integration Points
These tests connect C front-end type checking, attribute handling, and diagnostic formatting. Where multiline expected output blocks are present, they also integrate with caret/highlight rendering rather than stopping at a simple warning count.

## Risks
The biggest maintenance risk is diagnostic drift: wording, column numbers, or recovery timing can change even when the underlying semantic rule stays correct. Format tests span many language modes and extension dialects; new standards support or libc-compatibility changes can invalidate old assumptions in subtle ways.

## Test/Build Signals
`dg-do` requests `compile { target { ! *-*-mingw*`. Expected warnings: 8 `dg-warning` checks. False-positive guards: 2 `dg-bogus` checks. Build configuration of interest: `"-std=iso9899:1999 -pedantic -Wformat"`.
