# Research: sources/gcc/config/libstdc++-raw-cxx.m4

## Purpose
`libstdc++-raw-cxx.m4` computes low-level compiler and linker flags for building or testing against an uninstalled libstdc++ in the GCC build tree.

## Important APIs/Data Structures
Its macro `GCC_LIBSTDCXX_RAW_CXX_FLAGS` requires `ACX_NONCANONICAL_TARGET` and substitutes `LIBSTDCXX_RAW_CXX_CXXFLAGS` and `LIBSTDCXX_RAW_CXX_LDFLAGS`.

## Control Flow
The macro constructs flag strings from build-tree-relative target directories and exports them directly. There are no probes; the logic is deterministic based on target naming and expected GCC build layout.

## Dependencies
It depends on `ACX_NONCANONICAL_TARGET` and on GCC’s in-tree directory structure for target-specific libstdc++ outputs.

## Integration Points
Consumers use the substituted variables when they must invoke a C++ compiler against the just-built libstdc++ headers and libraries rather than the installed system copy.

## Risks
Because the paths are convention-based, layout changes in the GCC build tree will break the generated flags without an earlier configure warning.

## Test/Build Signals
There are no dedicated configure checks; correctness shows up when raw C++ test or helper invocations successfully include and link against the build-tree libstdc++.
