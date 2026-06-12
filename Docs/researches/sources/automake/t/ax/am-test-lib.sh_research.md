# Research: sources/automake/t/ax/am-test-lib.sh

## Purpose
Core Automake testsuite support library for full project-setup tests. It sanitizes the execution environment, creates disposable test trees, wraps tool invocations, and exposes high-level helpers that the rest of the `t/*.sh` scripts rely on.

## Important APIs/Data Structures
- Local shell functions: `cross_compiling`, `is_blocked_signal`, `single_quote`, `append_single_quoted`, `is_valid_varname`, `run_make`, `AUTOMAKE_run`, `AUTOMAKE_fails`.
- Important macros/variables touched: `clean`, `install`, `distcheck`, `AM_COLOR_TESTS`, `TESTS`, `XFAIL_TESTS`, `parallel-tests`, `AC_OUTPUT`, `AC_CONFIG_FILES`, `AM_INIT_AUTOMAKE`.
- Harness/tool entry points used directly: `cross_compiling`, `run_make`, `AUTOMAKE_run`, `command_ok_`, `AUTOMAKE_fails`, `count_test_results`, `get_shell_script`, `fetch_tap_driver`, `skip_all_`, `skip_`.
- Key helpers include `run_make`, `AUTOMAKE_run`, `AUTOMAKE_fails`, `extract_configure_help`, `grep_configure_help`, `using_gmake`, `make_can_chain_suffix_rules`, `useless_vpath_rebuild`, `count_test_results`, `fetch_tap_driver`, and install/distcheck helpers such as `yl_distcheck` and `null_install`. Public state includes cached probe variables like `am__using_gmake`, `am__can_chain_suffix_rules`, and `am__useless_vpath_rebuild`.

## Control Flow
The library starts by clearing inherited make and test-driver environment, then offers wrappers that parse options, redirect stdout/stderr to predictable files, and normalize behavior across GNU make and non-GNU makes. Later helpers synthesize `configure.ac` skeletons, fetch auxiliary scripts like `depcomp` or `tap-driver`, probe compiler/build-host capabilities, and summarize parallel-tests result counts.

## Dependencies
- External toolchain touchpoints: `$MAKE`, `$AUTOMAKE`.
- It depends on the base lifecycle from `test-lib.sh`, on standard shell tools (`grep`, `sed`, `awk`, `diff`, `chmod`, `rm`, `mkdir`, `cp`), on Autotools (`aclocal`, `autoconf`, `automake`, `libtoolize`, `configure`, `make`), and on Perl for signal and helper probes. Several later test scripts assume these helpers are already in scope via `test-init.sh`.

## Integration Points
This file is the main integration layer between minimal shell assertions and the real Automake toolchain. Almost every higher-level test script delegates build execution, output capture, distcheck/install probes, and TAP-driver retrieval through APIs defined here.

## Risks
Because the file centralizes environment cleanup and build wrappers, small changes can invalidate broad portions of the test suite or hide failures by redirecting output incorrectly. The caching helpers for make capability detection also encode tool-specific assumptions that are easy to break on niche shells or non-GNU makes.

## Test/Build Signals
- Prominent assertions/helpers visible in the source include `cross_compiling`, `run_make`, `AUTOMAKE_run`, `command_ok_`, `AUTOMAKE_fails`, `count_test_results`, `get_shell_script`, `fetch_tap_driver`.
- The file's opening comments frame the scenario as: -*- shell-script -*- it under the terms of the GNU General Public License as published by This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the.
- Strong signals include explicit redirection files (`stdout`, `stderr`, `output`), status validation via `run_make` and `AUTOMAKE_run`, summary counting in `count_test_results`, and self-checking helper probes such as `grep_configure_help` and the make capability tests.
