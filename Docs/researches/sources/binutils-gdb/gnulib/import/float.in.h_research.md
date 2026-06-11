# Research: sources/binutils-gdb/gnulib/import/float.in.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/float.in.h`
Purpose: gnulib wrapper/replacement for `<float.h>`, patching incorrect `long double` constants on specific OS/compiler combinations. It also optionally pulls in a glibc conversion workaround.

Important symbols/configuration: `@GUARD_PREFIX@`, `@INCLUDE_NEXT@`, `GNULIB_defined_long_double_union`, `gl_LDBL_MAX`, `@REPLACE_ITOLD@`. It overrides many `LDBL_*` macros on i386 BSDs, PowerPC AIX/Linux, and IRIX.

Dependencies: native `<float.h>` plus `float.c` for external `gl_LDBL_MAX`. Integration role is generated configuration glue between gnulib portability tests and the compilation environment.

Risks/study notes: many fixes rely on exact platform predicates and are inherently ABI/compiler fragile. Several replacements are not constant expressions in the C sense, which can affect use in constant-only contexts.
