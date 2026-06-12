# Research: sources/gcc/gcc/ginclude/stddef.h

## Purpose
This is GCC's large compatibility implementation of `<stddef.h>`. It provides core standard typedefs and macros such as `ptrdiff_t`, `size_t`, `wchar_t`, `wint_t`, `NULL`, `offsetof`, `max_align_t`, and newer `nullptr_t` / C23 additions while navigating many host-libc guard conventions.

## Important APIs/Data Structures
- Typedefs: `ptrdiff_t`, `size_t`, `wchar_t`, `wint_t`, `max_align_t`, and conditionally `nullptr_t`.
- Macros: `NULL`, `offsetof`, `unreachable`, `__STDC_VERSION_STDDEF_H__`.
- Partial-definition protocol via `__need_wchar_t`, `__need_size_t`, `__need_ptrdiff_t`, `__need_NULL`, `__need_wint_t`.
- Extensive guard macro handling for NetBSD, FreeBSD, Apple modules, VxWorks, BeOS, musl, DragonFly, and others.

## Control Flow
The file is entirely preprocessor-driven. It first decides whether it is doing a full header install or just one requested typedef, then conditionally defines each type only if the platform has not already done so. After type sections, it defines `NULL`, `offsetof`, and newer standard additions based on language mode. Many `#undef` operations normalize platform-specific guard states so GCC's definitions are not skipped accidentally.

## Dependencies
It may include `<machine/ansi.h>` or `<sys/_types.h>` on some systems and depends heavily on compiler predefined type macros such as `__PTRDIFF_TYPE__`, `__SIZE_TYPE__`, `__WCHAR_TYPE__`, `__WINT_TYPE__`, and `__has_feature(modules)` on Apple toolchains.

## Integration Points
This header is a key junction between GCC and the host libc header environment. Its `__need_*` protocol supports other headers that want only selected typedefs, and its platform guard logic is explicitly shaped around existing system header behavior.

## Risks
This file is structurally fragile because it encodes years of platform-specific typedef and guard workarounds. Header-order dependencies, libc changes, or new module behavior can create duplicate typedefs or missing type definitions. The many dialect-specific additions (`nullptr_t`, `unreachable`, C23 version macros) also make language-mode coverage important.

## Test/Build Signals
The strongest signals are preprocessing and compile matrix tests across operating systems, header inclusion orders, and standards modes. Because the file has no runtime logic, failures typically show up immediately as typedef conflicts, missing macros, or ABI-visible type mismatches.
