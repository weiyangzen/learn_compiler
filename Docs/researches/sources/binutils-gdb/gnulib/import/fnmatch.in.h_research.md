# Research: sources/binutils-gdb/gnulib/import/fnmatch.in.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/fnmatch.in.h`
Purpose: generated wrapper/substitute header for `<fnmatch.h>`. It defines missing flags/constants and redirects declarations to replacement symbols when configured.

Important symbols/configuration: `FNM_PATHNAME`, `FNM_NOESCAPE`, `FNM_PERIOD`, GNU flags like `FNM_CASEFOLD` and `FNM_EXTMATCH`, `rpl_fnmatch`, `GNULIB_POSIXCHECK`. Macro guards depend on `@HAVE_FNMATCH_H@` and `@REPLACE_FNMATCH@`.

Dependencies: gnulib declaration/warning macro framework copied into the generated header. Integration role is the public API layer ensuring callers see consistent constants and prototypes.

Risks/study notes: semantics of available flags depend on feature-test macros and replacement settings. The warning path documents that system `fnmatch` may be nonportable unless gnulib’s module is used.
