# Research: sources/gcc/libffi/Makefile.am

## Purpose
This Automake file defines how the `libffi` subtree in GCC is distributed, documented, compiled, linked, and integrated with GCC multilib rules.

## Important APIs/Data Structures
The key “APIs” are Automake variables and targets: `SUBDIRS`, `EXTRA_DIST`, `DISTCLEANFILES`, `info_TEXINFOS`, `AM_MAKEFLAGS`, `FLAGS_TO_PASS`, `pkgconfig_DATA`, `toolexeclib_LTLIBRARIES`, `noinst_LTLIBRARIES`, `libffi_la_SOURCES`, `EXTRA_libffi_la_SOURCES`, `TARGET_OBJ`, `libffi_la_LIBADD`, `AM_CFLAGS`, `libffi_la_LDFLAGS`, and recursive multilib overrides like `all-recursive` and `install-recursive`.

## Control Flow
Build flow starts with documentation conditionals: `GENINSRC` controls whether generated `doc/libffi.info` is copied back into the source tree, and `BUILD_DOCS` controls whether `makeinfo` actually generates that file. Library composition then combines common C sources with target-specific objects from `@TARGET_OBJ@`, optional `FFI_DEBUG` sources/flags, and optional version-script logic for GNU or Sun linkers. The end of the file overrides recursive targets to route through multilib-aware variants and then includes `../multilib.am` plus an optional target override makefile.

## Dependencies
It depends on Automake, Autoconf substitutions such as `@TARGET_OBJ@`, `$(TARGET)`, and conditional blocks from `configure`. It also shells out to `../libtool-ldflags`, uses `libffi.map.in`, and references GCC’s Texinfo include directory.

## Integration Points
This file ties `libffi` into GCC’s larger build system instead of a standalone upstream build. The `testsuite` and `man` subdirectories are part of the recursive build graph, multilib support is explicitly imported, and versioned shared library handling is coordinated with GCC/configure conditionals.

## Risks
This file has a lot of conditional build logic, so configuration skew is the main risk: missing `MAKEINFO`, target-specific object generation failures, mismatched version-script settings, or multilib flag propagation bugs can all break builds without touching source code. The duplicated source inventories between the installed and convenience libraries also require careful synchronization.

## Test/Build Signals
The file is full of build signals: explicit `testsuite` recursion, documentation stamp targets, `FFI_DEBUG` handling, version-script conditionals, and multilib target overrides. A good validation path is `autoreconf`/`automake` generation plus target-specific library builds with and without docs, debug, and versioned-shared-library options.
