# Research: sources/gcc/config/ld-symbolic.m4

## Purpose
`ld-symbolic.m4` detects whether GNU `ld` supports symbol-binding options used to tighten shared-library behavior and manage C++ new/delete symbol exposure.

## Important APIs/Data Structures
The file defines `ACX_PROG_LD_GNU_SYMBOLIC` and `ACX_PROG_LD_GNU_DYNAMIC_LIST_CPP_NEW`. It relies on `AC_LIB_PROG_LD_GNU`, cached results for the two linker flags, and mutable `LDFLAGS`.

## Control Flow
The first macro requires GNU-ld detection, then appends `-Wl,-Bsymbolic-functions` and performs a link test to cache support. The second requires the first macro, appends `-Wl,--dynamic-list-cpp-new`, and similarly caches whether the linker accepts the option.

## Dependencies
It depends on `AC_LIB_PROG_LD_GNU`, a working linker probe environment, and GNU linker semantics for the tested flags.

## Integration Points
Consumers can guard use of these linker flags based on the cache results, usually when building shared libraries that want more deterministic intra-library symbol resolution.

## Risks
Accepted linker flags do not guarantee the semantic intent matches every target or binutils version. The probes validate syntax acceptance, not downstream runtime symbol-lookup behavior.

## Test/Build Signals
Configure prints checks for `-Bsymbolic-functions` and `--dynamic-list-cpp-new`. Empty or negative cache results should suppress those flags in later build rules.
