# Research: sources/automake/t/python-virtualenv.sh

## Purpose
Check that python support can work well with virtualenvs. This test also works as a mild stress-test on the python support.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, check_install() shell helper, check_uninstall() shell helper, py_installed, skip_, framework_failure_, fatal_, python_has_pep3147.
- Autoconf/Automake macros referenced in fixtures: AC_INIT, AM_INIT_AUTOMAKE, AC_CONFIG_FILES, AC_PROG_CC, AM_PROG_AR, AC_PROG_RANLIB, AM_PATH_PYTHON, AC_OUTPUT, AM_MAKEFLAGS.
- Generated fixture files or directories observed in the script: configure.ac, Makefile.am, am_foo.py, __init__.py, foo.c, build.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as configure.ac, Makefile.am, am_foo.py, __init__.py, foo.c, build.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test "$py_version_pre" = "$py_version_post" \; test-run:; test -f "$py_site"/am_foo.py; test -f "$($MAKE get-pyexecdir ${1+"$@"})"/libquux.a; test -f "$($MAKE get-pyexecdir ${1+"$@"})"/am_virtenv/libzardoz.a; test ! -e "$py_site"/am_foo.py.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: 'cc python virtualenv'.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- distribution checks via distdir/distcheck
- Python installation and byte-compilation path logic

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Includes packaging or distribution validation through `distcheck` or `distdir`.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
