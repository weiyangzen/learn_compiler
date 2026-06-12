# Research: sources/gcc/config/lib-link.m4

## Purpose
`lib-link.m4` is the core library-discovery and rpath machinery used by gettext-era configure logic. It finds libraries, their dependent link flags, and matching include directories in a prefix-aware way.

## Important APIs/Data Structures
The key macros are `AC_LIB_LINKFLAGS`, `AC_LIB_HAVE_LINKFLAGS`, `AC_LIB_RPATH`, `AC_LIB_LINKFLAGS_BODY`, and `AC_LIB_APPENDTOVAR`. Important derived variables include `LIB<NAME>`, `LTLIB<NAME>`, `INC<NAME>`, `HAVE_LIB<NAME>`, `rpathdirs`, `ltrpathdirs`, and rpath capability variables such as `hardcode_libdir_flag_spec` and `hardcode_direct`.

## Control Flow
`AC_LIB_RPATH` runs `config.rpath` to derive platform-specific runtime-path conventions. `AC_LIB_LINKFLAGS` and `AC_LIB_HAVE_LINKFLAGS` both normalize the requested library name into shell-safe forms, then call `AC_LIB_LINKFLAGS_BODY`, which breadth-first searches the requested library plus declared dependencies across explicit prefix directories, user `LDFLAGS`, `.la` metadata, and archive/shared variants. `AC_LIB_HAVE_LINKFLAGS` additionally pushes the discovered include flags into `CPPFLAGS`, performs a link test with caller-supplied includes and code, defines `HAVE_LIB<NAME>` on success, and clears the library variables on failure.

## Dependencies
This file depends on `AC_LIB_PREPARE_PREFIX`, `AC_LIB_PROG_LD`, `AC_CANONICAL_HOST`, `AC_CONFIG_AUX_DIR_DEFAULT`, compiler and linker behavior, and helper scripts like `config.rpath`.

## Integration Points
Gettext, iconv, and other third-party library probes build directly on this file. Its `LIB*`, `LTLIB*`, and `INC*` outputs flow into generated makefiles and configure-time link checks throughout the tree.

## Risks
The algorithm is complex and string-heavy, combining prefix policy, dependency expansion, static/shared preferences, and platform-specific rpath handling. Misdetected `.la` metadata, stale cache entries, or user-supplied flags can produce overlinked or underlinked results that only fail later in the build.

## Test/Build Signals
Configure output includes `how to link with lib<name>` and `for lib<name>` lines. Positive signals are non-empty `LIB*` variables and successful caller link tests; negative ones are cleared variables or missing `HAVE_LIB<NAME>` defines.
