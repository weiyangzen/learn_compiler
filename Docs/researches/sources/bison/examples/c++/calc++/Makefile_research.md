# Research: sources/bison/examples/c++/calc++/Makefile

## Purpose
This standalone Makefile builds the `calc++` example, which is more complex than the single-file C++ examples because it combines Bison output, Flex output, and hand-written driver sources. Its purpose is to document the direct build steps outside the Automake tree.

## Important APIs/Data Structures
Important interfaces are `BASE`, `BISON`, `CXX`, `FLEX`, the `%.yy -> %.cc/%.hh/...` and `%.ll -> %.cc` generation rules, and explicit object dependencies such as `parser.o: parser.hh` and `scanner.o: parser.hh`. `CLEANFILES` enumerates all generated parser, location, and scanner artifacts.

## Control Flow
A normal build generates `parser.cc/parser.hh` from the grammar, `scanner.cc` from the Flex lexer, compiles every `.cc` file into `.o`, then links `calc++` from `calc++.o`, `driver.o`, `parser.o`, and `scanner.o`. The `run` target launches the executable in interactive mode.

## Dependencies
It depends on Bison, Flex, a C++ compiler, and the hand-written `driver` and scanner support files in the example directory. Because generated headers are real prerequisites, the make rules assume dependency ordering through explicit header edges.

## Integration Points
This Makefile integrates with the same source set that `sources/bison/examples/c++/calc++/local.mk` wires into the full test suite, and with `calc++.test`, which exercises the resulting program. It is the small reproducible build recipe for that example family.

## Risks
The main risks are stale generated headers and missing toolchain pieces, especially Flex C++ support. Because the build uses manually enumerated object files, adding or renaming support sources requires updating link dependencies here as well.

## Test/Build Signals
Build signals are the `calc++` executable and generated artifacts such as `parser.output`, `parser.html`, `parser.gv`, `location.hh`, and `scanner.cc`. The explicit `run` target and clean list show the intended development loop.
