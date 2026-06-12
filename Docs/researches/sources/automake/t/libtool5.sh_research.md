# Research: sources/automake/t/libtool5.sh

## Purpose
Shell-based Automake regression test that exercises `libtool5.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Test harness gate: `required='libtoolize'` controls whether prerequisites such as compilers, `libtoolize`, `emacs`, `GNUmake`, or `help2man` are available before the script runs.
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_OUTPUT`, `AC_PROG_CC`, `AC_PROG_LIBTOOL`, `AM_CONDITIONAL([COND1], [true])`, `AM_CONDITIONAL([COND2], [false])`, `AM_PROG_AR`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Observable command surface: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.

## Dependencies
- Environment prerequisite: `required='libtoolize'`. The script is intended to run only when those tools or platform capabilities are present.
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Exercises the Libtool integration path where Automake coordinates with libtool macros, `libtoolize`, helper scripts, and `_LTLIBRARIES` targets.

## Risks
- Optional prerequisites gate coverage; when the `required` toolchain is missing, this area may be skipped and regressions can remain hidden.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOMAKE`, `test`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
