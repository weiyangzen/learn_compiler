# Research: sources/binutils-gdb/libiberty/_doprnt.c

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libiberty/_doprnt.c`
- Purpose: compatibility implementation of `_doprnt` by parsing a format string and delegating each specifier to `fprintf`.
- Important symbols/configuration: helper macros `COPY_VA_INT`, `PRINT_CHAR`, `PRINT_TYPE`; supports flags, width/precision including `*`, length modifiers `h/l/L`, and common integer/float/string/pointer conversions; optional `TEST` harness compiles a standalone verifier.
- Dependencies/integration: depends on `config.h`, `ansidecl.h`, `safe-ctype.h`, stdio/varargs, and feature macros like `HAVE_LONG_LONG`, `HAVE_LONG_DOUBLE`, `HAVE__DOPRNT`.
- Risks/study notes: uses a fixed `specifier[128]` buffer with repeated `strcat`/manual appends, so pathological format strings could overflow it; unsupported specifiers abort the process; the implementation is format-parser glue, not a full standalone printf engine.
