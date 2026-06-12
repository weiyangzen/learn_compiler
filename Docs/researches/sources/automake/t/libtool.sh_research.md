# Research: sources/automake/t/libtool.sh

## Purpose
Shell-based Automake regression test that exercises `libtool.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Test harness gate: `required=libtool` controls whether prerequisites such as compilers, `libtoolize`, `emacs`, `GNUmake`, or `help2man` are available before the script runs.
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_DISABLE_SHARED`, `AC_LIBTOOL_DLOPEN`, `AC_PROG_LIBTOOL`, `AC_SUBST([LIBTOOL_DEPS])`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Observable command surface: `$ACLOCAL`, `$AUTOMAKE`, `grep`, `test`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.
- Assertions are expressed with shell status checks and pattern matches against generated files, installed artifacts, distribution trees, or diagnostics.

## Dependencies
- Environment prerequisite: `required=libtool`. The script is intended to run only when those tools or platform capabilities are present.
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Generated local inputs: `configure.ac`. These files are created in the scratch tree and then consumed by Autoconf, Automake, or `make`.
- Auxiliary scripts/files referenced directly: `ltmain.sh`, `config.guess`, `config.sub`. The source either stubs them out, copies them in, or validates their generated behavior.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOMAKE`, `grep`, `test`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Exercises the Libtool integration path where Automake coordinates with libtool macros, `libtoolize`, helper scripts, and `_LTLIBRARIES` targets.

## Risks
- Many checks are text-based, so benign formatting or wording changes in generated files and warnings can trigger failures.
- Optional prerequisites gate coverage; when the `required` toolchain is missing, this area may be skipped and regressions can remain hidden.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOMAKE`, `grep`, `test`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Primary verification mechanisms: `grep`. These are the explicit pass/fail signals emitted by the source.
- Generated artifacts examined or relied on: `configure.ac`. Assertions typically inspect derived `Makefile.in`, stderr/stdout, installed files, or dist trees after these inputs are processed.
