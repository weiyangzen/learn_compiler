# Research: sources/gcc/libcc1/Makefile.am

## Purpose
Defines the Automake source build for `libcc1`, `libcc1plugin`, and `libcp1plugin`, including include paths, linkage to `libiberty`, and install locations inside the GCC tree.

## Important APIs and Data Structures
- Automake variables `plugin_LTLIBRARIES` and `cc1lib_LTLIBRARIES` gate which libraries are built when plugins are enabled.
- Shared source groupings such as `shared_source` and `marshall_cxx_source` centralize file lists.
- Per-target variables like `libcc1plugin_la_SOURCES`, `libcc1_la_SOURCES`, `*_LIBADD`, and `*_LINK` define the actual build graph.

## Control Flow
This is declarative build logic rather than runtime code. The file computes common flags, filters problematic sanitizer and Darwin PIC options from inherited flags, chooses the most appropriate `libiberty` archive variant, and binds C versus C++ plugin targets to the correct front-end include directories.

## Dependencies
Depends on Automake/Libtool semantics, GCC build-directory layout, `libiberty`, generated warning and CET flags from configure, and parent-tree scripts like `libtool-ldflags`.

## Integration Points
This file is the source template that generates `Makefile.in`. It ties the libcc1 runtime code to GCC front-end headers and determines install paths used by plugin consumers.

## Risks
Flag rewriting is intentionally ad hoc, especially the forced `-fPIC` substitution and AddressSanitizer filtering. That makes the build more portable in GCC's environment but can mask configuration issues or diverge from top-level flags unexpectedly.

## Test/Build Signals
The main signal is successful `automake`/`configure` generation followed by library builds when `ENABLE_PLUGIN` is true. Because it is the source of `Makefile.in`, mismatches between the two files suggest regeneration drift.
