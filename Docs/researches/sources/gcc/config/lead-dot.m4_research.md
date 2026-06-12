# Research: sources/gcc/config/lead-dot.m4

## Purpose
`lead-dot.m4` determines whether the build filesystem allows names beginning with a dot, so automake-generated rules can choose portable hidden-file prefixes.

## Important APIs/Data Structures
Its macro `AM_SET_LEADING_DOT` computes and substitutes `am__leading_dot`, typically either `.` or `_`.

## Control Flow
The macro attempts to create and inspect a dot-prefixed filename in the build directory. If that succeeds, it keeps `am__leading_dot='.'`; otherwise it falls back to `_`, then exports the value with `AC_SUBST`.

## Dependencies
This is a shell/filesystem probe with no compiler requirements. It depends on the build directory permissions and naming semantics.

## Integration Points
Automake and related makefile fragments use `am__leading_dot` for stamp files and helper artifacts that are hidden on Unix-like filesystems when possible.

## Risks
The probe reflects the configure-time filesystem, which may differ from later build or install locations on unusual setups. That is usually acceptable because the value is mainly for build-tree artifacts.

## Test/Build Signals
The resulting `am__leading_dot` substitution is the main signal. Builds that unexpectedly use underscore-prefixed helper files instead of dotfiles indicate the probe fell back.
