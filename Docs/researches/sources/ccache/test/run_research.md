# Research: sources/ccache/test/run

## Purpose
This Bash script is the main shell-based integration test harness for ccache. It discovers suites, prepares isolated test environments, exposes assertion helpers, and drives suite execution from the build directory.

## Important APIs/Data Structures
- Global constants and flags include `skip_code=125`, host/compiler classification booleans, and exported paths such as `CCACHE`, `STORAGE_TEST_HELPER`, `STORAGE_TEST_CLIENT`, `HTTP_CLIENT`, and `HTTP_SERVER`.
- Failure/reporting helpers include `test_failed_internal`, `dump_failure_log`, `green/red/yellow/bold`, and `symlink_testdir_on_failure`.
- Assertion helpers cover stats, file existence/content, object equality, timestamps, permissions, and objdump-based debug-data checks.
- Environment/setup helpers include `find_compiler`, `remove_cache`, `clear_cache`, `reset_environment`, `run_suite`, `terminate_all_children`, and `TEST`.
- Suite discovery parses `test/CMakeLists.txt` for `addtest(...)` entries and sources matching `test/suites/*.bash` files.

## Control Flow
Startup validates the working directory, strips common host ccache directories from `PATH`, resolves default `CC` and `CCACHE`, and determines compiler and host OS flavor. It sources all suite files listed in `test/CMakeLists.txt`, ensures the harness is run from a build directory, creates `testdir/$$`, resolves the real compiler behind any ccache wrapper, and creates a wrapper compiler script with `CCACHE_DISABLE=1`. It then selects either requested suites or all suites, calls `run_suite` for each, and cleans the test directory unless `KEEP_TESTDIR` is set. Within each suite, `TEST` resets the environment, creates per-test run directories, and executes suite setup and assertions under a controlled cache/log configuration.

## Dependencies
The harness depends heavily on Bash plus common Unix utilities such as `perl`, `find`, `sed`, `awk`, `cmp`, `diff`, `tail`, and optionally `objdump`, `dumpbin.exe`, `eu-elfcmp`, `elfdump`, `strings`, and `xcrun`. It also depends on the built `ccache` binary, the storage helper/client executables, and the test suite scripts sourced at runtime.

## Integration Points
CTest invokes this script through `test/CMakeLists.txt`. It integrates fake compilers, storage helpers, the Python HTTP fixtures, and per-suite shell scripts into one consistent execution model. The environment variables exported here are the contract used by most integration suites.

## Risks
This is a large, stateful Bash harness with many implicit global variables, so small edits can have broad effects. Path handling intentionally rejects whitespace or unusual characters in the working directory. Platform branching is extensive, and some assertions depend on external tooling that may not be installed everywhere. Because suite discovery parses `CMakeLists.txt`, the test catalog and sourced suite files must stay aligned.

## Test/Build Signals
This script is the core integration-test signal path. `125` indicates skip, `0` indicates pass, and nonzero failures preserve logs and test data under `testdir/failed`. It also prints compiler/environment diagnostics up front, which helps interpret CI matrix behavior.
