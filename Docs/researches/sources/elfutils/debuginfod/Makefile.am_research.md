# Research: sources/elfutils/debuginfod/Makefile.am

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/debuginfod/Makefile.am`
- Purpose: Build/install rules for the debuginfod client library and debuginfod server/client binaries.
- Key symbols/configuration: Includes `config/eu.am`; extends include paths with libelf/libebl/libdw/libdwelf and pkg-config CFLAGS; disables `eu-` prefix for artifacts in this directory; selects static vs shared dependency wiring; conditionally builds `debuginfod`, `debuginfod-find`, `libdebuginfod.a`, `libdebuginfod_pic.a`, and manually links shared `libdebuginfod.so` using version script `libdebuginfod.map`.
- Dependencies/integration/risks: Depends on configure conditionals `DEBUGINFOD`, `LIBDEBUGINFOD`, `DUMMY_LIBDEBUGINFOD`, and many external libs (`libmicrohttpd`, `libcurl`, `sqlite3`, `libarchive`, `json-c`, rpm, crypto). Integration role is the subproject’s build graph and install logic. Risks include manual shared-library linking complexity, different static/shared dependency sets, and custom `installcheck` behavior that relies on `LD_LIBRARY_PATH`.
