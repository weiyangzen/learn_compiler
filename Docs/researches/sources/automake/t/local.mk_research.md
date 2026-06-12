# Research: sources/automake/t/local.mk

## Purpose
Defines how the Automake testsuite is executed by `make`, including log compilers, environment sanitization, included test lists, generated test fragments, and static test assets.

## Important APIs/Data Structures
- Make variables exported by the fragment: `AM_PL_LOG_FLAGS`, `AM_TAP_AWK`, `AM_TAP_LOG_DRIVER_FLAGS`, `AM_TESTSUITE_MAKE`, `AM_TESTSUITE_SIMULATING_NO_CC_C_O`, `AM_TESTS_ENVIRONMENT`, `AM_TESTS_FD_REDIRECT`, `AM_V_GEN)in`, `CONFIG_SHELL`, `LC_ALL`, `LOG_COMPILER`, `PATH`, `PERF_TEST_SUITE_LOG`, `PERL5LIB`, `PL_LOG_COMPILER`, `SH_LOG_COMPILER`. These are the primary data structures consumed by Automake or the generated `Makefile` logic.
- Included fragments: `$(srcdir)/%D%/list-of-tests.mk`, `$(srcdir)/%D%/testsuite-part.am`, `$(srcdir)/contrib/%D%/local.mk`, `%D%/CheckListOfTests.am`. Inclusion order matters because later fragments extend test lists, dependencies, and distribution sets.
- Path templating: `%D%` placeholders allow the fragment to be included from the source tree while preserving correct test-relative paths.
- Runtime/build helpers referenced by rules: `$(PERL)`, `$(MKDIR_P)`, `$(AM_TEST_RUNNER_SHELL)`, `$(SHELL)`, `sort`, `uniq`, `awk`, `sed`, `grep`.

## Control Flow
- The fragment establishes runner variables and environment sanitization before including the static and generated test lists.
- It adds rules that build helper scripts and the computed testsuite fragment, then wires validation targets like duplicate-name and shell-syntax checks into `check-local`.

## Dependencies
- Depends on included make fragments: `$(srcdir)/%D%/list-of-tests.mk`, `$(srcdir)/%D%/testsuite-part.am`, `$(srcdir)/contrib/%D%/local.mk`, `%D%/CheckListOfTests.am`. Missing or stale includes would change testsuite composition.
- External tools invoked or assumed: `$PERL`, `grep`, `test`, `sed`, `mv`, `rm`, `date`. These form the observable dependency chain for the scenario.

## Integration Points
- Integrates the `t/` subtree into the top-level build by defining how shell, TAP, and Perl tests are launched, distributed, generated, and validated.
- Its helper-generation rules (`test-defs.sh`, `shell-no-trail-bslash`, `cc-no-c-o`, `runtest`, `testsuite-part.am`) connect source fragments and runtime harness behavior.

## Risks
- The file is an inventory/driver fragment, so ordering and inclusion mistakes can silently change what the testsuite runs or distributes.
- Because it sets global harness behavior, small edits can have broad blast radius across shell, TAP, and Perl tests.

## Test/Build Signals
- Observable build signals are the resulting variable expansions and rules for `AM_PL_LOG_FLAGS`, `AM_TAP_AWK`, `AM_TAP_LOG_DRIVER_FLAGS`, `AM_TESTSUITE_MAKE`, `AM_TESTSUITE_SIMULATING_NO_CC_C_O`, `AM_TESTS_ENVIRONMENT`, `AM_TESTS_FD_REDIRECT`, `AM_V_GEN)in`, `CONFIG_SHELL`, `LC_ALL`, `LOG_COMPILER`, `PATH`, which downstream Automake generation and `make check` consume.
- The fragment contributes explicit validation hooks such as duplicate-name detection and shell syntax checks that surface during `make check`.
- Freshness of `testsuite-part.am` is a concrete build signal, because this fragment declares the dependencies that regenerate it from source inventories.
