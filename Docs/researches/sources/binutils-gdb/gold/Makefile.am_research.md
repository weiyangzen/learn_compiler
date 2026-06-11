# Research: sources/binutils-gdb/gold/Makefile.am

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gold/Makefile.am`
Purpose: Automake source for building the `gold` linker, `dwp`, `incremental-dump`, tests, and `libgold.a`. It defines source inventories, toolchain flags, install rules, and bootstrap/self-host tests.

Important symbols/configuration: `CCFILES`, `HFILES`, `YFILES`, `TARGETSOURCES`, `ALL_TARGETOBJS`, `THREADFLAGS`, `ZLIB`, `ZSTD_*`, `JANSSON_*`, `LIBIBERTY`, plugin-conditioned `LIBDL`, and bootstrap targets `ld1`, `ld2`, `ld3`, `ld4`, `ld1-r`, `ld2-r`. `AM_CPPFLAGS` bakes in `LOCALEDIR`, `BINDIR`, and tool paths.

Dependencies/integration: depends on top-level configure substitutions, BFD/config macro dirs, `libiberty`, optional plugin dlopen libs, zlib/zstd/jansson, bison for `yyscript.y`, and testsuite/po subdirs. It is the canonical editable build description that generates `Makefile.in`.

Risks: source lists and test rules are dense and duplicated through variable indirection. Bootstrap tests compare produced linkers bytewise, so they are sensitive to LTO/build-id/thread-count configuration and explicitly special-case some of that.

Study notes: for build research, this is the file to read, not `Makefile.in`. The treehash tests are notable because they assert determinism properties under differing thread counts and chunk sizes.
