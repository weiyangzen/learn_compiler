# Research: sources/bison/examples/c++/glr/Makefile

## Purpose
This standalone Makefile shows how to build the `c++-types` GLR example directly with GNU Make. It is a minimal recipe for generating a parser from the GLR grammar and linking the resulting program.

## Important APIs/Data Structures
The important interfaces are `BASE`, `BISON`, a pattern rule that emits `.c`, `.h`, `.html`, and `.gv` from `%.y`, the final link rule for `$(BASE)`, and `CLEANFILES` for generated reports and binaries. Despite living under `c++/glr`, the standalone build here drives a C output file.

## Control Flow
The control path is linear: `all` depends on the binary, Bison generates parser sources and reports, the C compiler links the executable from the generated object, `run` executes it, and `clean` removes generated artifacts.

## Dependencies
It depends on GNU Make, Bison with header/graph/html support, and a working C compiler. The grammar file must provide any referenced helper code internally because the standalone recipe only compiles the generated parser unit.

## Integration Points
This file is the direct-build counterpart to `sources/bison/examples/c++/glr/local.mk`, which integrates the same conceptual example into the project test suite with C++14 support and a separate `ast.hh`. Users can inspect this Makefile to understand the minimum Bison invocation.

## Risks
The naming can be misleading because the directory is `c++/glr` while the rule emits C artifacts from a `.y` file; if the example grows more auxiliary files, this minimal recipe can become incomplete. Portability is also limited to GNU Make-style pattern rules.

## Test/Build Signals
The intended signals are the `c++-types` executable and generated parser/report files such as `.output`, `.html`, and `.gv`. The presence of `run` indicates the example is expected to be interactively executable.
