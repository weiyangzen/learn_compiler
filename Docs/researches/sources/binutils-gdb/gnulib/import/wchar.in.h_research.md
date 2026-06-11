# Research: sources/binutils-gdb/gnulib/import/wchar.in.h

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/wchar.in.h`
Purpose: gnulib template for a replacement `<wchar.h>` that normalizes wide-character APIs across broken or incomplete libc implementations. It is generated via `@...@` substitutions and mainly manages include-order edge cases, type overrides (`wint_t`, `mbstate_t`), and declaration/remapping of many wide-char functions to `rpl_*` shims when configure says replacement is needed.

Important symbols/configuration: `_GL_ALREADY_INCLUDING_WCHAR_H`, `_@GUARD_PREFIX@_WCHAR_H`, `@HAVE_*@`, `@REPLACE_*@`, `@GNULIB_*@`, `GNULIBHEADERS_OVERRIDE_WINT_T`, `_GL_FUNCDECL_*`, `_GL_CXXALIAS_*`, `_GL_WARN_ON_USE`. It conditionally declares or remaps functions like `mbrtowc`, `wcsrtombs`, `wcwidth`, `wmemchr`, `wcsdup`, and many others, and bakes deallocation attributes into declarations for newer GCC.

Dependencies/integration: depends on `config.h`-driven substitutions plus gnulib macro infrastructure copied into the final generated header, and may include system `<features.h>`, `<stddef.h>`, `<crtdefs.h>`, and the system `<wchar.h>`. This header is a portability boundary for code that wants consistent wide-character ABI/signatures in binutils-gdb builds.

Risks: very macro-heavy, with platform-specific include recursion workarounds for HP-UX, MinGW, IRIX, uClibc, glibc, MSVC. Type overrides for `wint_t`/`mbstate_t` and symbol remapping can subtly change ABI or overload resolution, especially in C++ and on Windows.

Study notes: read it as a configure-driven dispatch layer, not as an implementation file. The interesting logic is the decision matrix for “use system”, “declare missing”, or “redirect to `rpl_*`”.
