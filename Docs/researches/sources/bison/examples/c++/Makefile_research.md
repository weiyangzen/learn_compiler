# Research: sources/bison/examples/c++/Makefile

## Purpose
This standalone GNU Make file demonstrates the minimal out-of-tree build for the top-level C++ examples `simple`, `variant`, and `variant-11`. It is intentionally small and emphasizes the Bison invocation pattern rather than portability.

## Important APIs/Data Structures
The key interfaces are make variables `BISON`, `CXX`, `CXXFLAGS`, and `PROGS`, plus pattern rules that transform `%.yy` into generated `.cc/.hh/.html/.gv` files and then compile each generated `.cc` into an executable. Target-specific assignments set `-std=c++14` for `simple` and `-std=c++11` for `variant-11`.

## Control Flow
Running `make all` builds every program in `PROGS`. For each source grammar, Bison emits parser and report artifacts, then the C++ compiler links the corresponding generated translation unit into an executable; `clean` removes generated `.cc` files and executables.

## Dependencies
It depends on GNU Make syntax, a `bison` executable that understands `--html` and `--graph`, and a C++ compiler such as `g++`. The actual grammar sources are expected to live next to this Makefile as `.yy` files.

## Integration Points
This file is a standalone companion to the richer Automake wiring in `sources/bison/examples/c++/local.mk`. It integrates with the C++ example grammars by codifying the direct commands users can run without building the full project.

## Risks
It only compiles single generated `.cc` units, so examples that need auxiliary scanner or driver sources are intentionally out of scope. Portability is also explicitly weak: non-GNU make or compilers with different standard-flag syntax may fail.

## Test/Build Signals
The build signals are the `simple`, `variant`, and `variant-11` binaries plus generated `.hh/.html/.gv` artifacts. The presence of target-specific language-standard flags also signals which compiler modes each example expects.
