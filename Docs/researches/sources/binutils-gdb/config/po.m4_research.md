# Research: sources/binutils-gdb/config/po.m4

Source group: `group-000167-d49da3a65c18`
Grouped report: `Docs/researches/groups/group-000167-d49da3a65c18_research.md`

## `sources/binutils-gdb/config/po.m4`
Defines `AM_PO_SUBDIRS`, the gettext/`po/` setup macro for configure. It depends on `AC_PROG_MAKE_SET`, `AC_PROG_INSTALL`, `AM_MKINSTALLDIRS`, `AM_NLS`, and `AM_PATH_PROG_WITH_TEST`; probes for GNU `msgfmt`, `gmsgfmt`, `xgettext`, and `msgmerge`, then uses `AC_OUTPUT_COMMANDS` to synthesize `POTFILES` and `po/Makefile` content from `POTFILES.in`, `LINGUAS`, `Makevars`, and `Rules-*`. Integration-wise, it bridges configure-time tool discovery with translation build targets like `POFILES`, `GMOFILES`, `UPDATEPOFILES`, and `CATALOGS`, honoring the `LINGUAS` environment variable. Main risks are heavy shell/sed dependence, legacy Autoconf idioms, side effects like deleting `messages.po`, and subtle path handling around relative `srcdir` and per-language filtering.
