# Research: sources/automake/t/no-extra-c-stuff.sh

## Purpose
Shell-based Automake regression test that exercises `no-extra-c-stuff.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_CONFIG_AUX_DIR([.])`, `AC_CONFIG_FILES`, `AC_INIT([$me], [1.0])`, `AC_OUTPUT`, `AC_PROG_CXX`, `AC_PROG_F77`, `AM_INIT_AUTOMAKE`, `AM_V_CC`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Observable command surface: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$FGREP`, `$EGREP`, `test`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.
- Assertions are expressed with shell status checks and pattern matches against generated files, installed artifacts, distribution trees, or diagnostics.

## Dependencies
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Auxiliary scripts/files referenced directly: `install-sh`. The source either stubs them out, copies them in, or validates their generated behavior.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$FGREP`, `$EGREP`, `test`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.

## Risks
- Many checks are text-based, so benign formatting or wording changes in generated files and warnings can trigger failures.
- Negative-path validation is part of the contract here, so an unexpected success can be just as significant as an outright failure.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$FGREP`, `$EGREP`, `test`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Primary verification mechanisms: `$FGREP`, `$EGREP`, `exit 1`. These are the explicit pass/fail signals emitted by the source.
