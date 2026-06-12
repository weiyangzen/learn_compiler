# Research: sources/gcc/gcc/testsuite/gcc.dg/format/format.h

## Purpose
This header is the shared scaffold for the `gcc.dg/format` suite. It normalizes attribute spellings, introduces stand-in libc types and prototypes, and provides a stable compile-only environment so each format test can focus on diagnostics instead of system headers.

## Important APIs/Data Structures
Extern or forward-declared APIs: `__attribute__`, `fprintf`, `printf`, `fprintf_unlocked`, `printf_unlocked`, `sprintf`, `vfprintf`, `vprintf`, `vsprintf`, `snprintf`, and 10 more. Important types or aliases: `_FILE`, `tm`, `wint_t`, `signed_size_t`, `ssize_t`, `unsigned_ptrdiff_t`, `quad_t`, `u_quad_t`, `FILE`. Key preprocessor definitions: `gnu_attr_printf`, `gnu_attr___printf__`, `gnu_attr_scanf`, `gnu_attr___scanf__`, `gnu_attr_strftime`, `gnu_attr___strftime__`, `USE_PRINTF`, `USE_SCANF`, `USE_STRFTIME`, `__WINT_TYPE__`, and 19 more. Included headers: `<stdarg.h>`, `<stddef.h>`.

## Control Flow
The header's control flow is preprocessor-driven. It first selects GNU-vs-system attribute spellings, then declares surrogate integer, size, wide-character, and libc interfaces, and finally rewrites selected names for MinGW targets so the format tests compile without linking against a particular host libc.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness to honor inline `dg-*` directives. Direct source dependencies include `<stdarg.h>`, `<stddef.h>`.

## Integration Points
This header is the integration spine for the surrounding `format/*.c` files. By centralizing prototypes, attribute macros, and host-type stand-ins, it lets many separate diagnostics tests share one stable compile-time ABI model.

## Risks
Format tests span many language modes and extension dialects; new standards support or libc-compatibility changes can invalidate old assumptions in subtle ways.

## Test/Build Signals
The file relies on compile success and the presence of its inline DejaGnu contract rather than runtime execution.
