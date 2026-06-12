# Research: sources/automake/t/ltcond2.sh

## Purpose
Shell-based Automake regression test that exercises `ltcond2.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Test harness gate: `required='cc native libtoolize'` controls whether prerequisites such as compilers, `libtoolize`, `emacs`, `GNUmake`, or `help2man` are available before the script runs.
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_OUTPUT`, `AC_PROG_CC`, `AC_PROG_LIBTOOL`, `AC_SUBST([HELLO_SYSTEM], [hello-generic.lo])`, `AM_CONDITIONAL([LINUX], [true])`, `AM_PROG_AR`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Generated make variables/targets: `EXTRA_libhello_la_SOURCES`, `bin_PROGRAMS`, `hello2_LDADD`, `hello2_SOURCES`, `hello_LDADD`, `hello_SOURCES`, `lib_LTLIBRARIES`, `libhello2_la_SOURCES`, `libhello_la_DEPENDENCIES`, `libhello_la_LIBADD`, `libhello_la_SOURCES`. These are the primary declarative structures Automake parses for the scenario.
- Observable command surface: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`, `./configure`, `grep`, `test`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It writes one or more `Makefile.am` or auxiliary fragments that encode the scenario, sometimes redefining them mid-script to cover multiple cases in one file.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.
- When runtime validation is needed, the script configures the scratch tree before invoking `make`, `make check`, `make distcheck`, or related targets.
- Assertions are expressed with shell status checks and pattern matches against generated files, installed artifacts, distribution trees, or diagnostics.

## Dependencies
- Environment prerequisite: `required='cc native libtoolize'`. The script is intended to run only when those tools or platform capabilities are present.
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Generated local inputs: `configure.ac`, `Makefile.am`. These files are created in the scratch tree and then consumed by Autoconf, Automake, or `make`.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`, `./configure`, `grep`, `test`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Exercises the Libtool integration path where Automake coordinates with libtool macros, `libtoolize`, helper scripts, and `_LTLIBRARIES` targets.

## Risks
- The scenario is sensitive to toolchain drift: changes in Autoconf, Automake, Libtool, compilers, or `make` can alter generated output or diagnostics and break assertions.
- Many checks are text-based, so benign formatting or wording changes in generated files and warnings can trigger failures.
- Optional prerequisites gate coverage; when the `required` toolchain is missing, this area may be skipped and regressions can remain hidden.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`, `./configure`, `grep`, `test`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Primary verification mechanisms: `grep`, `$MAKE check`, `test -f`. These are the explicit pass/fail signals emitted by the source.
- Generated artifacts examined or relied on: `configure.ac`, `Makefile.am`. Assertions typically inspect derived `Makefile.in`, stderr/stdout, installed files, or dist trees after these inputs are processed.
