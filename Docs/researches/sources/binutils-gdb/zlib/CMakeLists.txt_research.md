# Research: sources/binutils-gdb/zlib/CMakeLists.txt

Source group: `group-000667-d6f0eeb90bf2`
Grouped report: `Docs/researches/groups/group-000667-d6f0eeb90bf2_research.md`

## `sources/binutils-gdb/zlib/CMakeLists.txt`
- Purpose: standalone CMake build for bundled zlib, producing shared/static libraries plus optional examples/tests.
- Important symbols/configuration: project version `1.3.1`; `ZLIB_BUILD_EXAMPLES`; install path cache vars; feature probes `HAVE_OFF64_T`, `HAVE_FSEEKO`, `Z_HAVE_UNISTD_H`; generated files `zlib.pc` and `zconf.h`; targets `zlib` and `zlibstatic`.
- Dependencies: CMake check modules (`CheckTypeSize`, `CheckFunctionExists`, etc.), zlib source files, optional Windows resource `win32/zlib1.rc`, and Unix linker version script `zlib.map`.
- Integration role: parallel build system to the autotools setup in the same directory, suitable for consumers that want normal CMake packaging and example binaries.
- Risks: it always defines both shared and static targets regardless of `BUILD_SHARED_LIBS`; out-of-source builds may rename a source-tree `zconf.h` to `zconf.h.included`; `include_directories(${CMAKE_SOURCE_DIR})` is broad and can leak unrelated top-level headers into builds.
- Study notes: example/test targets are lightweight smoke coverage only. The install/export story is simple `.pc`/headers/libraries, not a modern CMake package config.
