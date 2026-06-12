# Research: sources/gcc/fixincludes/Makefile.in

## Purpose
This is the Autoconf-substituted build script for the `fixincludes` subproject. It defines how GCC builds the header-fixing tools, regenerates maintainer-generated inputs, runs checks, and installs the resulting programs and support files.

## Important APIs/data structures
Important variables include toolchain/configuration substitutions such as `CC`, `CFLAGS`, `WARN_CFLAGS`, `srcdir`, `target`, `target_noncanonical`, and the computed install directories `libsubdir`, `libexecsubdir`, `itoolsdir`, and `itoolsdatadir`. Key targets are `all`, `full-stamp`, `test-stamp`, `fixinc.sh`, `mkheaders`, `check`, and `install`. Object groups `ALLOBJ`, `TESTOBJ`, and `FIXOBJ` define which binaries get linked in one-process versus two-process modes.

## Control flow
The default target builds `all`, which depends on the configured `@TARGET@`, `fixinc.sh`, and `mkheaders`. Pattern rules compile `.c` to `.o`, then `full-stamp` or `test-stamp` link `fixincl`, while `$(AF)` links `applyfix`. Maintainer targets regenerate `fixincl.x`, `configure`, `config.h.in`, and `aclocal.m4`; `check` rebuilds generated checks and runs `check.sh`; install targets stage scripts, binaries, and README content into GCC's `install-tools` directories.

## Dependencies
It depends on a configured Autoconf environment, shell tools, `autogen`, `autoconf`, `autoheader`, `aclocal`, `sed`, libiberty, and sibling GCC files like `../gcc/BASE-VER`. The generated `Makefile` expects substituted values from `config.status` and related configure outputs.

## Integration points
`fixincludes` is part of GCC's installation pipeline: it produces tools that sanitize system headers for compiler use. This `Makefile.in` also integrates with maintainer workflows by regenerating `fixincl.x` from `fixincl.tpl` and `inclhack.def`, and by producing the installed `mkheaders` helper with the current GCC base version substituted in.

## Risks
There is duplicated `distclean : clean` logic and substantial dependence on generated files, so partial regenerations can leave confusing states. Because many commands use configured substitutions and auxiliary tools from neighboring directories, out-of-sync autotools outputs or missing maintainer tools will break regeneration even if ordinary builds still work.

## Test/build signals
Concrete signals are the presence of `fixincl`, `applyfix`, `fixinc.sh`, and `mkheaders`, plus the stamp files used to record successful link steps. The `check` target provides the clearest built-in verification path because it regenerates checks and runs the shipped test suite over `tests/base`.
