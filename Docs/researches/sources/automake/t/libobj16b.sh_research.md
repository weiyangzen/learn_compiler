# Research: sources/automake/t/libobj16b.sh

## Purpose
Shell-based Automake regression test that exercises `libobj16b.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Test harness gate: `required=cc` controls whether prerequisites such as compilers, `libtoolize`, `emacs`, `GNUmake`, or `help2man` are available before the script runs.
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_LIBOBJ`, `AC_LIBOBJ(liver)`, `AC_LIBOBJ(maude)`, `AC_LIBSOURCE(liver.c)`, `AC_LIBSOURCE(maude.c)`, `AC_OUTPUT`, `AC_PROG_CC`, `AC_PROG_RANLIB`, `AM_CONDITIONAL([MAUDE_COND], [test x"$MAUDE" = x"yes"])`, `AM_PROG_AR`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Generated make variables/targets: `extra_checks`, `libtu_a_LIBADD`, `libtu_a_SOURCES`, `noinst_LIBRARIES`. These are the primary declarative structures Automake parses for the scenario.
- Observable command surface: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`, `./configure`, `grep`, `test`, `sed`, `mv`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It writes one or more `Makefile.am` or auxiliary fragments that encode the scenario, sometimes redefining them mid-script to cover multiple cases in one file.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.
- When runtime validation is needed, the script configures the scratch tree before invoking `make`, `make check`, `make distcheck`, or related targets.
- Assertions are expressed with shell status checks and pattern matches against generated files, installed artifacts, distribution trees, or diagnostics.
- The script is multi-phase: it mutates generated inputs after an initial assertion pass to exercise a second code path in the same temporary tree.

## Dependencies
- Environment prerequisite: `required=cc`. The script is intended to run only when those tools or platform capabilities are present.
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Generated local inputs: `configure.proto`, `Makefile.am`, `maude.c`, `liver.c`, `extra-checks.am`. These files are created in the scratch tree and then consumed by Autoconf, Automake, or `make`.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`, `./configure`, `grep`, `test`, `sed`, `mv`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Touches the Autoconf libobj pipeline: generated `configure.ac` content influences `LIBOBJS` or `LTLIBOBJS`, which Automake maps into source, dependency, link, and distribution rules.
- Verifies distribution semantics, so it constrains what Automake ships in tarballs and how dist trees or VPATH trees are validated.

## Risks
- The scenario is sensitive to toolchain drift: changes in Autoconf, Automake, Libtool, compilers, or `make` can alter generated output or diagnostics and break assertions.
- Many checks are text-based, so benign formatting or wording changes in generated files and warnings can trigger failures.
- The test includes environment-sensitive edges such as timestamps, VPATH builds, parallelism, readonly trees, or host-shell differences, which are common sources of flakes.
- Optional prerequisites gate coverage; when the `required` toolchain is missing, this area may be skipped and regressions can remain hidden.
- Negative-path validation is part of the contract here, so an unexpected success can be just as significant as an outright failure.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`, `./configure`, `grep`, `test`, `sed`, `mv`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Primary verification mechanisms: `grep`, `$MAKE check`, `$MAKE distcheck`, `test ! -r`, `exit 1`. These are the explicit pass/fail signals emitted by the source.
- Generated artifacts examined or relied on: `configure.proto`, `Makefile.am`, `maude.c`, `liver.c`, `extra-checks.am`. Assertions typically inspect derived `Makefile.in`, stderr/stdout, installed files, or dist trees after these inputs are processed.
