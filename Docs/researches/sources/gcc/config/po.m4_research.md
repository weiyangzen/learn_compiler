# Research: sources/gcc/config/po.m4

## Purpose
`po.m4` prepares a `po/` translation subdirectory for build, update, and distribution tasks by locating GNU gettext tools and generating translation makefile inputs.

## Important APIs/Data Structures
The macro `AM_PO_SUBDIRS` requires `AC_PROG_MAKE_SET`, `AC_PROG_INSTALL`, `AM_MKINSTALLDIRS`, and `AM_NLS`. It discovers `MSGFMT`, `GMSGFMT`, `XGETTEXT`, and `MSGMERGE`, computes `POFILES`, `GMOFILES`, `UPDATEPOFILES`, `DUMMYPOFILES`, `CATALOGS`, and uses `AC_OUTPUT_COMMANDS` to generate `POTFILES` and `po/Makefile`.

## Control Flow
The macro always performs tool discovery, even with `--disable-nls`, so `make dist` remains functional. It uses `AM_PATH_PROG_WITH_TEST` to require GNU-compatible gettext utilities, then revalidates `GMSGFMT` and `XGETTEXT` manually. During output generation it scans configured makefiles, identifies `po` directories, normalizes `srcdir`, converts `POTFILES.in` into `POTFILES`, reads `LINGUAS` or obsolete `ALL_LINGUAS`, derives per-language file lists, filters install catalogs through the `LINGUAS` environment variable, and rewrites `Makefile.in` into `Makefile` with these computed values.

## Dependencies
This file depends on the GNU gettext command-line tools, on the shape of the `po/` directory, and on older Autoconf `AC_OUTPUT_COMMANDS` behavior for post-processing configured files.

## Integration Points
`gettext.m4` requires `AM_PO_SUBDIRS`, so this macro is part of the standard NLS stack. The generated `po/Makefile` and `POTFILES` become the operational center for translation builds and updates.

## Risks
The post-processing logic is shell- and sed-heavy and assumes conventional file layouts. Tool validation is stronger than simple path lookup, but stale generated files or unusual `LINGUAS` contents can still produce inconsistent catalog sets.

## Test/Build Signals
Positive signals include finding GNU `msgfmt`, `xgettext`, and `msgmerge`, plus configure messages about creating `po/POTFILES` and `po/Makefile`. Negative signals are tools being downgraded to `:` and empty `CATALOGS`.
