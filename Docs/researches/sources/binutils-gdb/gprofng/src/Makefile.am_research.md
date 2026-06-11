# Research: sources/binutils-gdb/gprofng/src/Makefile.am

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/Makefile.am`
- Purpose: Automake build description for the `gprofng` source subtree.
- Important configuration:
  - builds shared library `libgprofng.la` from the large `CCSOURCES`/`CSOURCES` lists; relevant files in this manifest are all included.
  - sets include paths into binutils/common/opcodes/bfd and optional zlib via `@zlibdir@` / `@zlibinc@`.
  - exports locale/sysconf/libdir macros through `AM_CPPFLAGS`.
  - generates parser outputs `QLParser.tab.cc`/`.hh` from `QLParser.yy`, requiring Bison 3.0.4+.
- Binary outputs: `gprofng-archive`, `gprofng-collect-app`, `gprofng`, `gprofng-display-text`, `gprofng-display-src`, `gprofng-gmon`.
- Linkage notes: explicitly links `-lpthread -ldl`, plus `libopcodes`, `libbfd`, zlib, and `CLOCK_GETTIME_LINK`; comment documents a `-pthread`/`-nostdlib` libtool issue.
- Integration role: authoritative manifest tying these source files into the build and defining parser-generation/build-order constraints.
- Risks/study notes: parser source timestamp hack (`touch QLParser.tab.cc`) is build-system-sensitive; source list ordering matters for maintenance because the library is monolithic.
