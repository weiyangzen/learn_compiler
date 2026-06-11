# Research: sources/binutils-gdb/gprofng/src/Makefile.in

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/Makefile.in`
Automake-generated build script for the gprofng `src` subtree. It builds `libgprofng.la` plus six frontends (`gprofng`, `gprofng-archive`, `gprofng-collect-app`, `gprofng-display-text`, `gprofng-display-src`, `gprofng-gmon`), wiring in `libbfd`, `libopcodes`, zlib, `-lpthread`, and `-ldl`, with include paths into sibling binutils directories.

Key configuration is in `CCSOURCES`/`CSOURCES`, `AM_CPPFLAGS`, `AM_CFLAGS`, and the `QLParser.tab.{cc,hh}` bison generation rule. Integration notes: installs `gprofng.rc` into `$(sysconfdir)` and adds legacy `gp-*` symlinks at install time; visible risk is the symlink loop includes `gp-display-html`, but no matching `gprofng-display-html` target appears in this file.
