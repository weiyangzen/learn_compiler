# Research: sources/gcc/libbacktrace/Makefile.am
## Purpose
- Defines how `libbacktrace` is built inside GCC, including selectable object-format backends, alternate allocation/view components, and a substantial native-only testsuite matrix.

## Important APIs/Data Structures
- Core Automake variables include `noinst_LTLIBRARIES`, `libbacktrace_la_SOURCES`, `EXTRA_libbacktrace_la_SOURCES`, `libbacktrace_la_LIBADD`, `check_PROGRAMS`, `TESTS`, `BUILDTESTS`, and `check_LTLIBRARIES`.
- Source group variables partition the implementation into backtrace entry logic, object-format readers, file-view backends, and allocation backends.
- Pattern rules generate specialized sources like `elf_32.c`, `elf_64.c`, `xcoff_32.c`, `xcoff_64.c`, and `elf_for_test.c`.

## Control Flow
- Declares a base `libbacktrace.la`, then conditionally adds extra test libraries and programs when `NATIVE`, `HAVE_ELF`, `HAVE_OBJCOPY_DEBUGLINK`, or `USE_DSYMUTIL` are enabled.
- Uses `$(BACKTRACE_FILE)`, `$(FORMAT_FILE)`, `$(VIEW_FILE)`, and `$(ALLOC_FILE)` to inject the configured backend objects into the library and test variants.
- Generates format-specialized sources with `sed`, builds multiple test executables, and optionally produces `.dSYM` bundles or debuglink fixtures.

## Dependencies
- Depends on GCC's top-level include and libgcc headers, libtool, platform conditionals, `objcopy`, `dsymutil`, and configure-selected backend variables.

## Integration Points
- This makefile ties libbacktrace's modular source layout to the GCC super-build.
- The test variants deliberately swap allocators and format readers to validate the same core library against multiple backend combinations.

## Risks
- The generated-source rules are string-replacement based; upstream changes to the matched `#error` lines or build-id macro can silently break specialization.
- Conditional backend assembly makes configuration coverage important; an unsupported native/test combination may leave some paths unbuilt for long periods.
- Because the library is `noinst`, integration expectations differ from a standalone installable library build.

## Test/Build Signals
- `BUILDTESTS`, `TESTS`, and `check_LTLIBRARIES` enumerate the native validation surface, including `unittest`, format-specific tests, and allocation-failure coverage.
- Successful configuration must resolve backend selector variables such as `BACKTRACE_FILE` and `FORMAT_FILE`.
