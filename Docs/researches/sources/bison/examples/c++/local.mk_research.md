# Research: sources/bison/examples/c++/local.mk

## Purpose
This is the top-level Automake aggregator for the C++ examples. It includes the `calc++` and GLR subdirectories and directly defines how the simpler `simple`, `variant`, and `variant-11` examples are extracted, built, tested, and cleaned.

## Important APIs/Data Structures
Its main build interfaces are `include` directives for sub-fragments, the `simple_extracted` and `simple_sources` lists, conditional `check_PROGRAMS` blocks for `simple`, `variant`, and `variant-11`, per-target `CPPFLAGS`/`CXXFLAGS`, and distribution variables such as `dist_cxx_DATA` and `EXTRA_DIST`.

## Control Flow
When Automake evaluates the file, it first incorporates the subexample fragments, then defines the `simple` example as a generated source set tracked via `BUILT_SOURCES`. Conditional blocks add programs and tests depending on `ENABLE_CXX` or `ENABLE_CXX11`, while `CLEANFILES` records generated headers and parser outputs to remove.

## Dependencies
It depends on the project's compiler feature probes (`ENABLE_CXX`, `ENABLE_CXX11`), shared warning-flag variables, and the extraction workflow defined in `sources/bison/examples/local.mk`. The generated `.cc` files are assumed to be rebuilt when `$(dependencies)` change.

## Integration Points
This file is the integration bridge between the project-wide examples infrastructure and the specific C++ example grammars/tests. It also standardizes how generated headers are found by keeping `CPPFLAGS` pointed at the build tree or example directories as appropriate.

## Risks
Because it mixes extracted sources, conditionally generated outputs, and multiple language-standard gates, the main risk is partial coverage: a small change in feature detection can drop an example from `make check` without obvious parser errors. Stale extracted or generated files are another maintenance hazard.

## Test/Build Signals
The most visible signals are conditional `check_PROGRAMS` and `TESTS` entries for `simple`, `variant`, `variant-11`, plus the shipping list in `dist_cxx_DATA`. `CLEANFILES` enumerates the expected parser byproducts for these examples.
