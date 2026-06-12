# Research: sources/automake/t/libtool-macros.sh

## Purpose
Shell-based Automake regression test that exercises `libtool-macros.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_PROG_LIBTOOL`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Observable command surface: `$ACLOCAL`, `test`, `sed`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.
- Assertions are expressed with shell status checks and pattern matches against generated files, installed artifacts, distribution trees, or diagnostics.

## Dependencies
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- External tools invoked or assumed: `$ACLOCAL`, `test`, `sed`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Exercises the Libtool integration path where Automake coordinates with libtool macros, `libtoolize`, helper scripts, and `_LTLIBRARIES` targets.

## Risks
- Main risk is regression in generated build logic or diagnostics that the source treats as stable.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `test`, `sed`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Primary verification mechanisms: `test -f`. These are the explicit pass/fail signals emitted by the source.
