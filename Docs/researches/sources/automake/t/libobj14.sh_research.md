# Research: sources/automake/t/libobj14.sh

## Purpose
Shell-based Automake regression test that exercises `libobj14.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_LIBSOURCE([bar.c])`, `AC_OUTPUT`, `AC_PROG_CC`, `AM_CONDITIONAL([CASE], [:])`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Observable command surface: `$ACLOCAL`, `$AUTOMAKE`, `test`, `sed`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.

## Dependencies
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOMAKE`, `test`, `sed`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Touches the Autoconf libobj pipeline: generated `configure.ac` content influences `LIBOBJS` or `LTLIBOBJS`, which Automake maps into source, dependency, link, and distribution rules.

## Risks
- Main risk is regression in generated build logic or diagnostics that the source treats as stable.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOMAKE`, `test`, `sed`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
