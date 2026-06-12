# Research: sources/gcc/config/gc++filt.m4

## Purpose
`gc++filt.m4` provides a single configure-time probe, `GCC_PROG_GNU_CXXFILT`, that locates a GNU-compatible `c++filt` binary for demangling C++ symbols in GCC build or tooling flows.

## Important APIs/Data Structures
The macro uses `AC_ARG_VAR` to allow an explicit `CXXFILT` override, `AC_CACHE_CHECK` to memoize discovery in `ac_cv_path_CXXFILT`, and `AC_PATH_PROGS_FEATURE_CHECK` plus `_AC_PATH_PROG_FLAVOR_GNU` to reject non-GNU implementations.

## Control Flow
Configure first honors a user-supplied `CXXFILT`. If unset, it searches `PATH` for `c++filt` and `gc++filt`, filters candidates through the GNU flavor check, caches the winning path, and finally assigns `CXXFILT=$ac_cv_path_CXXFILT`.

## Dependencies
This file depends on standard Autoconf path-search machinery and on the internal GNU-flavor helper `_AC_PATH_PROG_FLAVOR_GNU`. It does not introduce extra compile or link probes.

## Integration Points
Projects include this macro from `configure.ac` when they need a demangler path in generated make variables or helper scripts. The cache variable allows repeated configure reruns to avoid redundant filesystem scanning.

## Risks
The macro assumes GNU `c++filt` behavior is required and acceptable across host setups. If only a non-GNU demangler is present, discovery silently yields an empty or unchanged `CXXFILT`, shifting failure to downstream users.

## Test/Build Signals
Successful runs emit `checking for GNU c++filt...` with a concrete path. Negative signals are an empty result or later build failures in consumers that expect a working demangler binary.
