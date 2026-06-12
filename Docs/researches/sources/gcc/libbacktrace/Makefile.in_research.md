# Research: sources/gcc/libbacktrace/Makefile.in

## Purpose
`Makefile.in` is the generated Automake build script template for `libbacktrace`. It defines how the static convenience library, allocator variants, format-specific test helpers, and the `check` test suite are compiled, linked, and cleaned before `configure` substitutes platform-dependent variables and conditionals.

## Important APIs/Data Structures
- Automake variables drive most behavior: `noinst_LTLIBRARIES`, `check_LTLIBRARIES`, `check_PROGRAMS`, `TESTS`, `MAKETESTS`, `BUILDTESTS`, `CLEANFILES`, and per-target `*_SOURCES`, `*_LDADD`, `*_LDFLAGS`.
- Source groupings are centralized in `BACKTRACE_FILES`, `FORMAT_FILES`, `VIEW_FILES`, and `ALLOC_FILES`, then reused in `EXTRA_libbacktrace_la_SOURCES` and `libbacktrace_la_LIBADD`.
- Conditional `am__append_*` variables gate targets for ELF, DWARF5, pthreads, zlib, zstd, build-id, minidebug, and native-only test paths.
- `check-TESTS` and the generated `*.log` rules implement Automake’s TAP-like test-driver flow.

## Control Flow
- `configure` fills in compiler, feature, and platform substitutions, then `make all` builds `config.h` and `libbacktrace.la`.
- The library is assembled from common objects plus one selected backtrace implementation, object-format reader, view backend, and allocator backend.
- Native test builds add specialized libraries such as `libbacktrace_alloc.la`, `libbacktrace_noformat.la`, `libbacktrace_elf_for_test.la`, and `libbacktrace_instrumented_alloc.la`.
- `make check` expands `TESTS`, generates per-test `.log` and `.trs` files, and dispatches programs or scripts such as `allocfail.sh`, `btest`, `unittest`, and format-specific tests through Automake’s log driver.
- `CLEANFILES` removes generated binaries, debug artifacts, stripped copies, and helper outputs to reset the test workspace.

## Dependencies
- Generated from `Makefile.am` by Automake 1.15.1 and tied to `configure`, `aclocal.m4`, `libtool` macros, and GCC `../config/*.m4` files.
- Uses `libtool` link rules, shell utilities, and Automake’s test harness variables.
- Relies on `config.h` substitutions and compiler/linker flags such as `WARN_FLAGS`, `PIC_FLAG`, `CET_HOST_FLAGS`, and `CLOCK_GETTIME_LINK`.

## Integration Points
- Integrates the library sources with multiple allocator and format backends by selecting `$(BACKTRACE_FILE)`, `$(FORMAT_FILE)`, `$(VIEW_FILE)`, and `$(ALLOC_FILE)`.
- Connects `allocfail.c` to the `allocfail` binary and `allocfail.sh` to the scripted allocation-failure sweep.
- Connects `btest.c` to `btest`, `btest_alloc`, and `btest_lto`, making it a primary externally visible API regression test.
- Exposes optional native-only test coverage for compressed debug info, build-id, minidebug, ELF/XCOFF/Mach-O/PECOFF format readers, and threaded paths.

## Risks
- Because this file is generated, manual edits are fragile and can be overwritten by Automake regeneration.
- Extensive conditional logic means coverage differs sharply by host/toolchain features; a passing build on one platform does not imply all test paths were exercised.
- Manual dependency handling is intentionally incomplete around `unwind.h`, so build behavior depends on surrounding GCC tree conventions.
- Large `CLEANFILES` patterns can hide which generated artifacts are essential for debugging failed tests.

## Test/Build Signals
- `check_PROGRAMS` includes `allocfail`, `btest`, `unittest`, and many conditional binaries, showing these are first-class test entry points.
- `TESTS` explicitly includes `allocfail.sh` plus generated test executables and make-driven tests.
- `libbacktrace_TEST_CFLAGS = ... -g` indicates tests are built with debug info to validate line and symbol resolution.
- `btest.log`, `btest_alloc.log`, `btest_lto.log`, `unittest.log`, and `allocfail.sh.log` rules show expected log artifacts from `make check`.
