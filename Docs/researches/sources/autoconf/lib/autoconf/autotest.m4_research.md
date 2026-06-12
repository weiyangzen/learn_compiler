# Research: sources/autoconf/lib/autoconf/autotest.m4

## Purpose
`autotest.m4` bridges Autoconf and Autotest by generating per-test-suite `atconfig` files that describe source/build directory layout and selected tool paths.

## Important APIs/Data Structures
The sole substantive macro is `AC_CONFIG_TESTDIR(TEST-DIRECTORY, [AUTOTEST-PATH])`. It emits shell-variable assignments such as `at_testdir`, `abs_builddir`, `at_srcdir`, `at_top_srcdir`, `AUTOTEST_PATH`, `SHELL`, and optionally `EXEEXT`, `ERL`, `ERLC`, and `ERLCFLAGS`.

## Control Flow
`AC_CONFIG_TESTDIR` expands to an `AC_CONFIG_COMMANDS` block that writes `$1/atconfig` during `config.status` execution. The generated file records build/source directory paths, compatibility aliases, and optional tool variables when related macros were provided elsewhere. The second argument defaults `AUTOTEST_PATH` to the test directory itself.

## Dependencies
It depends on `AC_CONFIG_COMMANDS`, `m4_provide_if`, and shell variables prepared by the main configure process such as `ac_abs_builddir`, `ac_srcdir`, and `CONFIG_SHELL`. Optional integration exists with compiler extension detection and the Erlang macros from `erlang.m4`.

## Integration Points
The top-level `configure.ac` in this subset invokes `AC_CONFIG_TESTDIR([tests])`, so Autoconf's own tests rely on this macro. When Erlang language support is in use, Autotest suite setup inherits `ERL` and `ERLC` values through this interface.

## Risks
The macro writes files through heredoc content embedded inside `config.status`, so quoting rules are delicate. Consumers must call it once per test directory; repeated or inconsistent use could produce overlapping command blocks.

## Test/Build Signals
The primary signal is generation of `tests/atconfig` (or equivalent suite-local files) containing correct absolute and relative directory variables. Optional signals include propagated `EXEEXT` and Erlang tool variables when those features are enabled.
