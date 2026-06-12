# Research: sources/bison/examples/c++/calc++/local.mk

## Purpose
This Automake fragment wires the `calc++` example into the project build and test graph. It handles generated parser files, avoids overly global `BUILT_SOURCES`, and conditionally enables the example only when Flex's C++ mode and the C++ toolchain are available.

## Important APIs/Data Structures
The main build structures are the custom `.yy.stamp` suffix rule, the `calcxx_sources_extracted`, `calcxx_sources_generated`, and `calcxx_sources` lists, plus Automake variables such as `check_PROGRAMS`, `nodist_%C%_calc___SOURCES`, `TESTS`, `CLEANFILES`, and `CLEANDIRS`.

## Control Flow
Generation flows through `%D%/parser.stamp`: generated outputs depend on the stamp, missing outputs trigger stamp regeneration, and object compilation depends on the generated source list. Under `FLEX_CXX_WORKS` and `ENABLE_CXX`, Automake then builds the program, registers the test, and packages extracted sources.

## Dependencies
It depends on Automake conventions, `$(YACCCOMPILE)`, working Flex C++ scanner support, and the hand-written `driver` and scanner files listed in the source arrays. It also assumes the project-level `dependencies` variable correctly captures when the parser must be regenerated.

## Integration Points
This file integrates upward into `sources/bison/examples/c++/local.mk` and downward into `calc++.test` and the extracted/generated `calc++` sources. The `CPPFLAGS` deliberately point at both source and build directories so generated headers and local headers are resolved together.

## Risks
The stamp-file recovery logic is a maintenance hotspot: if generated outputs or dependency lists drift, incremental builds can become stale or loop unexpectedly. Conditional gating on Flex/C++ availability also means example coverage varies by platform.

## Test/Build Signals
Build signals include a conditional `check_PROGRAMS` entry for `calc++`, test registration via `TESTS`, and a clean list covering `parser.cc`, `parser.hh`, `location.hh`, scanner output, and macOS `.dSYM` directories.
