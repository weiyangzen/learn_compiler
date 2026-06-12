# Research: sources/gcc/config/lib-prefix.m4

## Purpose
`lib-prefix.m4` centralizes prefix-aware include and library search policy so configure scripts automatically look under the same installation prefix as previously installed dependencies.

## Important APIs/Data Structures
The file defines `AC_LIB_ARG_WITH`, `AC_LIB_PREFIX`, `AC_LIB_PREPARE_PREFIX`, and `AC_LIB_WITH_FINAL_PREFIX`. Important variables are `acl_final_prefix`, `acl_final_exec_prefix`, `additional_includedir`, `additional_libdir`, and the `--with-lib-prefix` policy knob.

## Control Flow
`AC_LIB_PREPARE_PREFIX` computes the eventual final `prefix` and `exec_prefix` values even though configure has not finished normalizing them yet. `AC_LIB_WITH_FINAL_PREFIX` temporarily rebinds those variables to evaluate a block in final-prefix context. `AC_LIB_PREFIX` then optionally derives include and library directories from that context or an explicit `--with-lib-prefix=DIR`, skips obvious standard directories and duplicates, and appends `-I...` to `CPPFLAGS` and `-L...` to `LDFLAGS` only when the directories exist and policy allows.

## Dependencies
The macros depend on `AC_PROG_CC`, `AC_CANONICAL_HOST`, and surrounding configure variables such as `includedir`, `libdir`, `GCC`, and `host_os`.

## Integration Points
This file supports `lib-link.m4` and any configure logic that wants consistent prefix-driven dependency search without hardcoding the install layout in every individual library probe.

## Risks
The heuristic intentionally suppresses `/usr/local` additions on GCC/Linux to avoid redundant system paths, which can surprise users with unconventional toolchain setups. Because it mutates global `CPPFLAGS` and `LDFLAGS`, ordering with other macros matters.

## Test/Build Signals
There is little direct configure chatter; the visible signal is whether `CPPFLAGS` and `LDFLAGS` gain prefix-derived search paths. Wrong values typically surface as later library or header lookup failures.
