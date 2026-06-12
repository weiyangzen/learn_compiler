# Research: sources/automake/t/cxx-lt-demo.sh

## Purpose
Demo on Libtool/C++ support.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`, `am_create_testdir`, `VERBOSE`.
- Autoconf/Automake entry points under test include `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_CANONICAL_HOST`, `AC_CANONICAL_BUILD`, `AC_PROG_CXX`, `AM_PROG_AR`, ....
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`, `AUTOMAKE_OPTIONS`, `TEST_EXTENSIONS`, `SH_LOG_COMPILER`, `TESTS`, `bin_PROGRAMS`, `zardoz_SOURCES`, `zardoz_LDADD`, `AM_CPPFLAGS`, `lib_LTLIBRARIES`, ....
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `src/Makefile.am`, `lib/Makefile.am`, `try.in`, `src/main.cc`, `lib/libfoo.c++`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets, uses harness-managed `run_make` calls.
- Control flow includes shell loops to iterate over repeated checks and conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `'libtoolize c++'`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`, the harness `run_make` helper.
- Supporting shell utilities include `grep`, `chmod`, `mkdir`, `mv`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.
- Mixed-language compiler and linker selection is an integration point when the scenario depends on C++ support.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Mixed C/C++ builds can silently pick the wrong compiler, linker, or object naming rules if Automake language inference regresses.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f src/main.$(OBJEXT)`; `test -f lib/libfoo.lo`; `grep "target *(" "$(srcdir)/libfoo.c++" >>$@-t`; `test "`./src/zardoz`" = 'Howdy, Testsuite!'`; `ls -l . ax # For debugging.`, ....
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
