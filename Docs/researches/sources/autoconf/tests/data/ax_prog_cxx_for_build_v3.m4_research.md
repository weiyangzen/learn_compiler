# Research: sources/autoconf/tests/data/ax_prog_cxx_for_build_v3.m4

## Purpose

This file snapshots `AX_PROG_CXX_FOR_BUILD`, the C++ analogue of the build-machine compiler detection macro. It locates a native C++ compiler and preprocessor for helper binaries that must execute on the build machine.

## Important APIs/data structures

- Public alias and macro: `AU_ALIAS([AC_PROG_CXX_FOR_BUILD], [AX_PROG_CXX_FOR_BUILD])` and `AX_PROG_CXX_FOR_BUILD`.
- Key outputs: `CXX_FOR_BUILD`, `CXXCPP_FOR_BUILD`, `CXXFLAGS_FOR_BUILD`, `CPPFLAGS_FOR_BUILD`, `CXXCPPFLAGS_FOR_BUILD`.
- Internal mechanism: `pushdef` remapping of host-oriented variables and cache names to build-oriented variants, plus explicit save/restore of `cross_compiling` and `ac_tool_prefix`.

## Control flow

The macro requires `AX_PROG_CC_FOR_BUILD` first, then ordinary C++ compiler and preprocessor support plus host canonicalization. It temporarily redirects Autoconf's C++ discovery variables into `*_FOR_BUILD` names, forces `cross_compiling=no` and clears `ac_tool_prefix` so probes target the build machine, runs `AC_PROG_CXX` and `AC_PROG_CXXCPP`, restores saved globals and all macro rebinding, and finally exports the build-specific substitution variables.

## Dependencies

- Depends directly on `AX_PROG_CC_FOR_BUILD`.
- Uses standard Autoconf macros `AC_PROG_CXX`, `AC_PROG_CXXCPP`, `AC_CANONICAL_HOST`, `AC_SUBST`.
- Relies on Autoconf's internal expectation that host/build semantics can be redirected via macro rebinding.

## Integration points

- Used in projects that compile C++ generator tools or host utilities during a larger cross-build.
- Complements `AX_PROG_CC_FOR_BUILD`; callers that need both C and C++ helper compilers can use the pair without colliding with host compiler settings.

## Risks

- The approach is tightly coupled to Autoconf variable naming and internal probe behavior.
- Temporary mutation of `cross_compiling` and `ac_tool_prefix` is subtle; restoration bugs would affect subsequent configure logic.
- Unlike the C variant, this file does not compute build-side executable/object suffixes itself, so callers rely on the earlier C build probe for that context.

## Test/build signals

- Success is visible through substituted `*_FOR_BUILD` variables and normal Autoconf compiler check output.
- Failures surface during `AC_PROG_CXX`/`AC_PROG_CXXCPP` execution, but within the build-machine namespace rather than the main host one.
- As a `tests/data` fixture, it also signals compatibility expectations for Autoconf test cases that consume archived third-party macros.
