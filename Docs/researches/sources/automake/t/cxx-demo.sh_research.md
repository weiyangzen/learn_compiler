# Research: sources/automake/t/cxx-demo.sh

## Purpose
Demo on C++ support.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`, `am_create_testdir`, `CC`.
- Autoconf/Automake entry points under test include `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_SUBST`, `AC_PROG_CXX`, `AC_DEFINE`, `AC_CONFIG_HEADERS`, ....
- Generated `Makefile.am` data is organized around variables such as `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `common_sources`, `AM_CPPFLAGS`, `play_SOURCES`, `work_SOURCES`, `work_CXXFLAGS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `work.h++`, `play.hh`, `common.hpp`, `work.cxx`, `play.c++`, `foo.cpp`, `sub/bar.cc`, `exp.play`, ....

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOHEADER`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes shell loops to iterate over repeated checks and conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `c++`, `native execution when runtime output is compared`.
- Primary external tools are `aclocal`, `autoheader`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `diff`, `mkdir`, `tr`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- Generated configuration headers feed into later compilation or installation steps, making configure-time output part of the integration contract.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.
- Mixed-language compiler and linker selection is an integration point when the scenario depends on C++ support.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Mixed C/C++ builds can silently pick the wrong compiler, linker, or object naming rules if Automake language inference regresses.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f play.$(OBJEXT)`; `test -f foo.$(OBJEXT)`; `test -f sub/bar.$(OBJEXT)`; `test -f work-foo.$(OBJEXT)`; `test -f sub/work-bar.$(OBJEXT)`, ....
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
