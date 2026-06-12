# Research: sources/gcc/gcc/testsuite/gcc.dg/format/attr-2.c

## Purpose
This `gcc.dg/format` regression targets printf attribute semantics. The file is a compile-only diagnostic matrix designed to keep GCC's format parser, attribute handling, and caret rendering stable across front-end changes.

## Important APIs/Data Structures
Primary local entry points: `foo`. Extern or forward-declared APIs: `tformatprintf`, `tformat__printf__`, `tformatscanf`, `tformat__scanf__`, `tformatstrftime`, `tformat__strftime__`, `tformatstrfmon`, `tformat__strfmon__`, `t__format__printf`, `t__format____printf__`, and 6 more. Key preprocessor definitions: `DONT_GNU_PROTOTYPE`. Included headers: `"format.h"`.

## Control Flow
The file's runtime structure is usually a single parameterized test function such as `foo` containing a long matrix of library-style calls. Real control flow is deliberately shallow; the compiler's format parser, type checker, and diagnostic renderer do the substantive work.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness to honor inline `dg-*` directives. Important build flags: `"-std=gnu99 -Wformat"`. Direct source dependencies include `"format.h"`. Most C format tests rely on the local `format.h` shim instead of system headers so type widths and attribute spellings stay deterministic.

## Integration Points
These tests connect C front-end type checking, attribute handling, and diagnostic formatting. Where multiline expected output blocks are present, they also integrate with caret/highlight rendering rather than stopping at a simple warning count.

## Risks
The biggest maintenance risk is diagnostic drift: wording, column numbers, or recovery timing can change even when the underlying semantic rule stays correct. Format tests span many language modes and extension dialects; new standards support or libc-compatibility changes can invalidate old assumptions in subtle ways.

## Test/Build Signals
`dg-do` requests `compile`. Expected warnings: 18 `dg-warning` checks. Build configuration of interest: `"-std=gnu99 -Wformat"`.
