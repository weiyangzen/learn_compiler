# Research: sources/automake/t/libobj-no-dependency-tracking.sh

## Purpose
Shell-based Automake regression test that exercises `libobj-no-dependency-tracking.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_CONFIG_LIBOBJ_DIR([foo])`, `AC_LIBOBJ([foo])`, `AC_OUTPUT`, `AC_PROG_CC`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Generated make variables/targets: `AUTOMAKE_OPTIONS`, `LDADD`, `bin_PROGRAMS`. These are the primary declarative structures Automake parses for the scenario.
- Observable command surface: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `test`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It writes one or more `Makefile.am` or auxiliary fragments that encode the scenario, sometimes redefining them mid-script to cover multiple cases in one file.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.
- When runtime validation is needed, the script configures the scratch tree before invoking `make`, `make check`, `make distcheck`, or related targets.
- The script is multi-phase: it mutates generated inputs after an initial assertion pass to exercise a second code path in the same temporary tree.

## Dependencies
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Generated local inputs: `configure.ac`, `Makefile.am`, `foo/foo.c`. These files are created in the scratch tree and then consumed by Autoconf, Automake, or `make`.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `test`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Touches the Autoconf libobj pipeline: generated `configure.ac` content influences `LIBOBJS` or `LTLIBOBJS`, which Automake maps into source, dependency, link, and distribution rules.
- Connects to Automake manual-page support by checking section-specific variables, generated manpages, or install/distribution behavior for `man` targets.

## Risks
- The scenario is sensitive to toolchain drift: changes in Autoconf, Automake, Libtool, compilers, or `make` can alter generated output or diagnostics and break assertions.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `test`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Generated artifacts examined or relied on: `configure.ac`, `Makefile.am`, `foo/foo.c`. Assertions typically inspect derived `Makefile.in`, stderr/stdout, installed files, or dist trees after these inputs are processed.
