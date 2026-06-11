# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/complex-parts.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/complex-parts.c`
Purpose: tests printing and convenience extraction of C99 complex values. Key symbols/config: `z1/z2/z3` for `double/float/long double complex`, `keep_around()` with inline asm memory clobber to defeat optimization, final breakpoint. Dependencies/integration: `<complex.h>` and compiler complex support. Risks/study notes: `keep_around` is the key anti-optimization trick; scalar locals provide contrast for debugger helpers like `$_creal`/`$_cimag`.
