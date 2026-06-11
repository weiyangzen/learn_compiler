# Research: sources/binutils-gdb/zlib/contrib/minizip/Makefile.am

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/Makefile.am`
Purpose: Automake recipe for packaging `libminizip`, headers, pkg-config metadata, and optional demo binaries.

Important symbols/configuration:
- `lib_LTLIBRARIES = libminizip.la`
- `COND_DEMOS` gates `miniunzip` and `minizip`.
- `WIN32` conditional adds `iowin32.c`/`iowin32.h`.
- `libminizip_la_SOURCES` includes `ioapi.c`, `mztools.c`, `unzip.c`, `zip.c`, and optional Win32 IO.
- `libminizip_la_LDFLAGS = ... -version-info 1:0:0 -lz`

Dependencies:
- Autotools/Libtool environment and top-level zlib source/build directories.

Integration role:
- Canonical packaged build definition for the minizip library subset.

Risks:
- Demo program name is `miniunzip` here, while the standalone makefile target is `miniunz`; downstream packagers need to notice the mismatch.
- Assumes external zlib build tree layout via `../..`.

Study notes:
- This file shows the intended install surface: library, public headers, and `minizip.pc`.
