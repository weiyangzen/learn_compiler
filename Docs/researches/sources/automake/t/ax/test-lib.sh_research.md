# Research: sources/automake/t/ax/test-lib.sh

## Purpose
Base shell harness for Automake tests. It normalizes shell behavior, defines failure/skip primitives, manages temporary directories and traps, and optionally layers TAP support on top.

## Important APIs/Data Structures
- Local shell functions: `_am_exit`, `warn_`, `fail_`, `skip_`, `fatal_`, `framework_failure_`, `skip_all_`, `am_keeping_testdirs`.
- Sourced helpers: `test-defs.sh`, `tap-functions.sh`.
- Important macros/variables touched: `clean`, `AM_TESTS_FD_REDIRECT`.
- Harness/tool entry points used directly: `skip_`, `skip_all_`, `plan_`, `am_test_setup`.
- Important entry points are `warn_`, `fail_`, `skip_`, `fatal_`, `framework_failure_`, `rm_rf_`, `unindent`, `seq_`, `am_set_exit_traps`, `am_exit_trap`, and `am_test_setup`. Data/state includes `me`, `stderr_fileno_`, `am_test_protocol`, `am_test_subdir`, and the `keep_testdirs` cleanup policy.

## Control Flow
Startup computes the current test name, sources `test-defs.sh`, installs exit and signal traps, conditionally sources `tap-functions.sh`, and exposes utility functions. `am_test_setup` then processes requirements, creates the test directory unless disabled, prints context, and leaves later scripts in a consistent tracing mode.

## Dependencies
- Direct helper dependencies: `test-defs.sh`, `tap-functions.sh`.
- It depends on `test-defs.sh` for package-specific settings and on `tap-functions.sh` when TAP mode is active. Runtime dependencies are intentionally small: portable POSIX shell features plus standard utilities like `sed`, `chmod`, `rm`, and `ls`.

## Integration Points
Every `t/*.sh` driver that sources `test-init.sh` inherits this lifecycle. `am-test-lib.sh` extends it rather than replacing it, so changes here affect both helper-heavy tests and trivial parser/regression tests.

## Risks
Trap behavior, cleanup semantics, and `set -e` compatibility are fragile across old shells. If `am_exit_trap` or the `unset` compatibility shim regresses, failures can be misclassified as skips or temporary trees can leak and pollute later tests.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `skip_`, `skip_all_`, `plan_`, `am_test_setup`.
- The file's opening comments frame the scenario as: -*- shell-script -*- it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the.
- Build/test signals are mostly harness-level: explicit exit codes (`1`, `77`, `99`), automatic cleanup, TAP plan handling, and the final keep-or-remove decision in `am_exit_trap`.
