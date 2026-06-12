# Research: sources/automake/t/objc-megademo.sh

## Purpose
Shell-based Automake regression test that exercises `objc-megademo.sh` through generated Autoconf/Automake inputs and command-line assertions.

## Important APIs/Data Structures
- Test harness gate: `required=libtoolize` controls whether prerequisites such as compilers, `libtoolize`, `emacs`, `GNUmake`, or `help2man` are available before the script runs.
- Harness entry point: `. test-init.sh` supplies the scratch test directory, common helpers, tool variables like `$ACLOCAL`/`$AUTOMAKE`, and failure helpers such as `fatal_` or `AUTOMAKE_fails` when used.
- Autoconf/Automake macros under test: `AC_CACHE_CHECK`, `AC_CONFIG_AUX_DIR([build-aux])`, `AC_CONFIG_FILES([Makefile])`, `AC_CONFIG_HEADERS([config.h])`, `AC_CONFIG_MACRO_DIR([m4])`, `AC_CONFIG_SRCDIR([play.c])`, `AC_INIT([play], [1.3], [bug-automake@gnu.org])`, `AC_LANG_POP([Objective C++])`, `AC_LANG_POP([Objective C])`, `AC_LANG_PROGRAM`, `AC_LANG_PUSH([Objective C++])`, `AC_LANG_PUSH([Objective C])`. These are written into generated `configure.ac` fragments and then expanded by the autotools pipeline.
- Generated make variables/targets: `bin_PROGRAMS`, `lib_LTLIBRARIES`, `libfoo_la_SOURCES`, `play_LDADD`, `play_LDFLAGS`, `play_SOURCES`. These are the primary declarative structures Automake parses for the scenario.
- Observable command surface: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$AUTOHEADER`, `$MAKE`, `./configure`, `test`, `cp`, `rm`. The script uses these commands to generate build files, configure a temporary tree, and assert on outputs.

## Control Flow
- The script bootstraps a temporary package by writing or appending `configure.ac` content that selects the feature under test.
- It writes one or more `Makefile.am` or auxiliary fragments that encode the scenario, sometimes redefining them mid-script to cover multiple cases in one file.
- It runs the relevant Autotools stages to translate the generated inputs into `Makefile.in`, `configure`, helper scripts, or warnings.
- When runtime validation is needed, the script configures the scratch tree before invoking `make`, `make check`, `make distcheck`, or related targets.
- The script is multi-phase: it mutates generated inputs after an initial assertion pass to exercise a second code path in the same temporary tree.

## Dependencies
- Environment prerequisite: `required=libtoolize`. The script is intended to run only when those tools or platform capabilities are present.
- Depends on the Automake shell test harness from `test-init.sh`, which provides tool variables, temporary-directory setup, and common assertion helpers.
- Generated local inputs: `configure.ac`, `Makefile.am`, `play.h`, `play.c`, `playxx.cxx`, `playo.m`, `playoxx.mm`, `foo.h`, `foo.c`, `fooxx.cxx`, `fooo.m`, `foooxx.mm`. These files are created in the scratch tree and then consumed by Autoconf, Automake, or `make`.
- External tools invoked or assumed: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$AUTOHEADER`, `$MAKE`, `./configure`, `test`, `cp`, `rm`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates with the Automake testsuite as a standalone shell case sourced through `local.mk`/`list-of-tests.mk`, using the common `test-init.sh` conventions.
- Exercises the Libtool integration path where Automake coordinates with libtool macros, `libtoolize`, helper scripts, and `_LTLIBRARIES` targets.
- Connects to Automake manual-page support by checking section-specific variables, generated manpages, or install/distribution behavior for `man` targets.
- Verifies distribution semantics, so it constrains what Automake ships in tarballs and how dist trees or VPATH trees are validated.

## Risks
- The scenario is sensitive to toolchain drift: changes in Autoconf, Automake, Libtool, compilers, or `make` can alter generated output or diagnostics and break assertions.
- The test includes environment-sensitive edges such as timestamps, VPATH builds, parallelism, readonly trees, or host-shell differences, which are common sources of flakes.
- Optional prerequisites gate coverage; when the `required` toolchain is missing, this area may be skipped and regressions can remain hidden.

## Test/Build Signals
- Build/test pipeline exercised: `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$AUTOHEADER`, `$MAKE`, `./configure`, `test`, `cp`, `rm`. These commands indicate whether the file stops at static generation checks or runs a configured build as well.
- Primary verification mechanisms: `$MAKE distcheck`, `exit 1`. These are the explicit pass/fail signals emitted by the source.
- Generated artifacts examined or relied on: `configure.ac`, `Makefile.am`, `play.h`, `play.c`, `playxx.cxx`, `playo.m`, `playoxx.mm`, `foo.h`, `foo.c`, `fooxx.cxx`, `fooo.m`, `foooxx.mm`. Assertions typically inspect derived `Makefile.in`, stderr/stdout, installed files, or dist trees after these inputs are processed.
