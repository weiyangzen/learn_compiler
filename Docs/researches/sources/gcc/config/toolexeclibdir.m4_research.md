# Research: sources/gcc/config/toolexeclibdir.m4

## Purpose
This file provides one configure macro, `GCC_WITH_TOOLEXECLIBDIR`, that exposes a user override for the installation directory used for libraries produced by a cross compiler. Its main job is to normalize the user-supplied path and make the result available to later configure logic.

## Important APIs/Data Structures
`AC_DEFUN([GCC_WITH_TOOLEXECLIBDIR], ...)` publishes the macro for inclusion in a larger configure script.
`AC_ARG_WITH(toolexeclibdir, ...)` creates the `--with-toolexeclibdir=DIR` option and populates `with_toolexeclibdir`.
The macro’s only persistent data structure is the shell variable `with_toolexeclibdir`, which becomes `no` when the option is omitted.

## Control Flow
When `--with-toolexeclibdir` is present, the macro enters a small normalization branch. A value of `/` is preserved as-is, while any other value ending in `/` is rewritten with a trailing slash removed using `sed`.
If the option is not supplied, the fallback action sets `with_toolexeclibdir=no`, signaling that default installation path logic elsewhere should remain in control.

## Dependencies
The macro depends on standard Autoconf interfaces `AC_DEFUN`, `AC_ARG_WITH`, and `AS_HELP_STRING`.
Its only external command dependency is `sed`, used to trim a trailing slash from non-root paths.
There are no compile or link probes in this file.

## Integration Points
This macro is a configuration-front-end hook for later install-directory computations in GCC’s build system. Other configure fragments can inspect `with_toolexeclibdir` and decide whether to honor the user override or keep computed defaults.
Because it does not call `AC_SUBST`, the integration point is the shell variable itself rather than direct Makefile substitution from this file alone.

## Risks
The normalization logic is intentionally narrow. It removes only one trailing slash and does not canonicalize relative paths, duplicate separators inside the string, or symlink-resolved locations.
The sentinel value `no` is a shell convention rather than a typed state, so downstream code must interpret it consistently.
The use of backticks and `sed` is portable in older Autoconf style, but it keeps path handling in shell text form and can be sensitive to unusual characters if downstream code does not quote carefully.

## Test/Build Signals
The main signal is the final value of `with_toolexeclibdir` in configure output or logs.
A successful explicit override yields either the exact `/` string or a slash-trimmed directory path.
An omitted option yields `with_toolexeclibdir=no`, indicating no custom tool execution library directory was requested.
