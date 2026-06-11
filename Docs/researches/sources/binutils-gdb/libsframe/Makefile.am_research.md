# Research: sources/binutils-gdb/libsframe/Makefile.am

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libsframe/Makefile.am`
- Purpose: automake input for building `libsframe` and its headers, docs, and tests.
- Important symbols/config: `AM_CPPFLAGS` includes `../include` and `../libctf`; warning flags come from `@ac_libsframe_warn_cflags@`; library versioning uses `libtool-version` and optional linker version scripts via `HAVE_LD_VERSION_SCRIPT`/`HAVE_SOLARIS_LD`; installation depends on `INSTALL_LIBBFD`.
- Dependencies/integration/risks/study notes: integrates the `sframe.c`, `sframe-dump.c`, and `sframe-error.c` sources into `libsframe.la`, with `doc/local.mk` and `testsuite/local.mk` folded in. Public headers are exported only in install-enabled builds. The file is build-configuration only; symbol-export behavior is primarily delegated to linker support.
