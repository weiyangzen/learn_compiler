# Research: sources/bison/examples/c++/glr/local.mk

## Purpose
This Automake fragment integrates the C++ GLR `c++-types` example into the Bison build and test suite. It manages generated parser outputs through a stamp file and gates the example on C++14 support.

## Important APIs/Data Structures
Important build structures include `%D%/c++-types.stamp`, `nodist_%C%_c___types_SOURCES`, `dist_%C%_c___types_SOURCES`, `%C%_c___types_CPPFLAGS`, `%C%_c___types_CXXFLAGS`, `TESTS`, and `CLEANFILES`. `ast.hh` is treated as a distributed hand-written source, while parser outputs are build-generated.

## Control Flow
The fragment first ensures generated parser outputs are recreated through the stamp target when needed, then makes object compilation depend on those generated sources. Inside `if ENABLE_CXX14`, it registers the program, its test, compiler flags, and packaged inputs.

## Dependencies
It depends on Automake, the global `dependencies` variable used for Bison regeneration, and a toolchain that satisfies `ENABLE_CXX14`. It also assumes generated parser files named `c++-types.cc` and `c++-types.hh` plus `location.hh` are produced by the selected skeleton.

## Integration Points
This file plugs into `sources/bison/examples/c++/local.mk`, ships `ast.hh`, and exercises the example through `c++-types.test`. The include flags tie together source-dir assets like `ast.hh` and build-dir generated headers.

## Risks
Stamp-based regeneration can mask missing files or stale dependencies if the source list changes without updating the fragment. Feature gating is also important: platforms without a suitable C++14 compiler silently lose this test coverage.

## Test/Build Signals
The build/test signals are the conditional `check_PROGRAMS += %D%/c++-types`, `TESTS += %D%/c++-types.test`, and cleanup of generated parser, output, and `location.hh` files. `EXTRA_DIST` also records that the original `.yy` and test script are distributed.
