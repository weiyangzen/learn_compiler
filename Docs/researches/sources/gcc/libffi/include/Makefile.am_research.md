# Research: sources/gcc/libffi/include/Makefile.am

## Purpose
This Automake fragment defines how libffi's public and private headers in `include/` are distributed, generated, and installed. It is the source template that expands into the much larger generated `include/Makefile.in`.

## Important APIs/Data Structures
The important variables are `AUTOMAKE_OPTIONS`, `DISTCLEANFILES`, `noinst_HEADERS`, `EXTRA_DIST`, `gcc_version`, `toollibffidir`, and `toollibffi_HEADERS`. `noinst_HEADERS` keeps internal build-only headers local, while `toollibffi_HEADERS` identifies the installed public header pair `ffi.h` and `ffitarget.h`.

## Control Flow
There is no procedural logic here; the file declaratively states build metadata. Automake reads it, computes install/uninstall rules, and expands the shell substitution for `gcc_version` so generated headers install under GCC's target/version-specific include directory.

## Dependencies
It depends on Automake processing plus the `@get_gcc_base_ver@` substitution supplied from configure-time machinery. The installation path also depends on `libdir`, `target_alias`, and the GCC `BASE-VER` file in the parent tree.

## Integration Points
This file bridges configure output to the public header installation contract. It keeps `ffi_common.h`, `ffi_cfi.h`, and `tramp.h` private while exposing the generated `ffi.h` and the architecture link `ffitarget.h` selected by `configure.ac`.

## Risks
The shell-based `gcc_version` computation ties header installation to GCC source-tree conventions, so using libffi outside that layout could break include placement. Because `ffitarget.h` is generated or linked, incorrect configure selection propagates directly into installed headers.

## Test/Build Signals
The main signals are whether Automake can produce `include/Makefile.in` and whether `make install` places `ffi.h` and `ffitarget.h` under the computed GCC include directory. `DISTCLEANFILES=ffitarget.h` also signals that the build expects this header to be regenerated or relinked cleanly.
