# Research: sources/gcc/config/lib-ld.m4

## Purpose
`lib-ld.m4` provides gettext/libtool-derived linker discovery helpers that identify the correct `ld` and whether it is GNU `ld`.

## Important APIs/Data Structures
The macros are `AC_LIB_PROG_LD_GNU` and `AC_LIB_PROG_LD`. Important state includes `with_gnu_ld`, `acl_cv_prog_gnu_ld`, `acl_cv_path_LD`, `LD`, `GCC`, `host`, and a computed `PATH_SEPARATOR`.

## Control Flow
`AC_LIB_PROG_LD_GNU` asks `$LD -v` and greps for `GNU` or `with BFD`. `AC_LIB_PROG_LD` parses `--with-gnu-ld`, requires compiler and host canonicalization, derives a candidate linker from `gcc -print-prog-name=ld` when possible, otherwise scans `PATH`, preferring GNU or non-GNU `ld` according to policy, errors if no acceptable linker is found, and finally delegates back to `AC_LIB_PROG_LD_GNU`.

## Dependencies
The file depends on `AC_PROG_CC`, `AC_CANONICAL_HOST`, `AC_PROG_EGREP`, shell path scanning, and compiler-driver support for printing tool locations.

## Integration Points
Other portability macros, especially `AC_LIB_RPATH`, rely on these results before computing shared-library search and rpath behavior.

## Risks
Parsing linker identity from `-v` output is heuristic. Multi-toolchain environments can also confuse the preference logic if `gcc` and `PATH` disagree about which `ld` should be used.

## Test/Build Signals
Key configure lines are `checking for ld used by GCC`, `checking for GNU ld`, and the final resolved `LD` path. A configure error about no acceptable `ld` is the explicit failure mode.
