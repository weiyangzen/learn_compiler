# Research: sources/gcc/config/zlib.m4

## Purpose
This file controls whether GCC should use its in-tree zlib copy or an installed system zlib. It does not probe zlib functionality directly; instead it sets include and library path substitutions based on a single configure option.

## Important APIs/Data Structures
The file exports one macro, `AM_ZLIB`.
It initializes two substituted variables: `zlibdir` and `zlibinc`.
`AC_ARG_WITH(system-zlib, ...)` exposes the `--with-system-zlib` option and uses `with_system_zlib` as its decision variable.
`AC_SUBST` publishes `zlibdir` and `zlibinc` for generated Makefiles.

## Control Flow
The macro starts with defaults pointing at the bundled zlib: `-L$(top_builddir)/../zlib` for library search and `-I$(top_srcdir)/../zlib` for headers.
It then parses `--with-system-zlib`. If the user explicitly passes `yes`, both variables are cleared, signaling that downstream build rules should rely on normal system search paths instead of the bundled copy.
Finally, the macro substitutes the resulting values into configure output.

## Dependencies
This file depends on `AC_DEFUN`, `AC_ARG_WITH`, `AS_HELP_STRING`, and `AC_SUBST`.
It has no compiler, linker, pkg-config, or runtime probe dependencies.
The default bundled-path behavior assumes the surrounding source and build directory layout places zlib as a sibling directory to the consuming component.

## Integration Points
`zlibdir` and `zlibinc` are meant to flow directly into Makefile link and include flags.
The macro gives packagers a simple toggle between vendored and system dependency management without changing downstream make logic.
Because system-zlib mode only clears explicit paths, the final resolution of `-lz` or header lookup still depends on other build rules outside this file.

## Risks
There is no validation that bundled zlib actually exists at the assumed relative path or that system zlib is installed when the override is enabled.
Clearing the path variables is a minimal interface; if other build fragments forget to add the actual zlib library name, this macro alone does not guarantee correct linkage.
The option only treats `yes` specially. Any other explicit value leaves the bundled defaults intact, so misuse of the flag may fail silently.

## Test/Build Signals
The main signals are the substituted values of `zlibdir` and `zlibinc`.
Bundled mode yields explicit `../zlib` include and library paths in generated build files.
System mode yields empty substitutions, indicating that no in-tree zlib search paths should be injected by this macro.
