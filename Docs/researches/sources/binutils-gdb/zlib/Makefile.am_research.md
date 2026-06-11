# Research: sources/binutils-gdb/zlib/Makefile.am

Source group: `group-000667-d6f0eeb90bf2`
Grouped report: `Docs/researches/groups/group-000667-d6f0eeb90bf2_research.md`

## `sources/binutils-gdb/zlib/Makefile.am`
- Purpose: zlib’s automake source definition inside the larger binutils/gdb build.
- Important symbols/configuration: `ZLIB_SOURCES`; conditional `TARGET_LIBRARY` switch between `libz_convenience.la` and installed `libz.a`; `AM_CFLAGS = $(CET_FLAGS)`; `AM_MAKEFLAGS` variable forwarding workaround; inclusion of `../multilib.am`.
- Dependencies: automake/libtool conditionals, top-level config variables, and multilib machinery from the parent tree.
- Integration role: integrates zlib either as a convenience library for in-tree linking or as a target-side archive under `toolexeclibdir`, fitting the cross-toolchain build model.
- Risks: duplicated variable forwarding in `AM_MAKEFLAGS` is easy to let drift; source list includes generated/configured headers, so generation order matters; this build path does not model the shared-library/examples setup from CMake.
- Study notes: this file is the human-maintained source of truth; [`Makefile.in`](sources/binutils-gdb/zlib/Makefile.in) is its generated expansion.
