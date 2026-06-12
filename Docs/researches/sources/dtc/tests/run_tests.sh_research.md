# Research: sources/dtc/tests/run_tests.sh

## Purpose
Acts as the master shell harness for the DTC/libfdt test suite. It groups tests by type, wraps binaries and helper scripts, handles optional valgrind/Python/YAML paths, generates transient fixtures such as shared objects from assembler output, and emits PASS/FAIL summaries per invoked scenario.

## Important APIs/Data Structures
- High-value shell functions include ``base_run_test()`, `shorten_echo()`, `run_test()`, `run_sh_test()`, `wrap_test()`, `run_wrap_test()`, `wrap_error()`, `run_wrap_error_test()`, `check_align()`, `run_dtc_test()`, `asm_to_so()`, `asm_to_so_test()`, `run_fdtget_test()`, `run_fdtput_test()`, `run_fdtdump_test()`, `run_fdtoverlay_test()`, `libfdt_overlay_tests()`, `dtc_overlay_tests()``.
- Environment variables `CC`, `PYTHON`, `NO_PYTHON`, `NO_YAML`, `QUIET_TEST`, `VALGRIND`, `TOPLEVEL`, and `TMP` shape execution mode and optional coverage.
- The script’s large test-group functions (`libfdt_tests`, `dtc_tests`, `cmp_tests`, `dtbs_equal_tests`, `fdtget_tests`, `fdtput_tests`, `utilfdt_tests`, `fdtdump_tests`, `fdtoverlay_tests`, `pylibfdt_tests`) are effectively the suite registry.

## Control Flow
- Initializes tool/environment defaults, parses command-line switches, and optionally enables valgrind or test-type filtering.
- Provides low-level wrappers (`base_run_test`, `run_test`, `run_sh_test`, `run_wrap_test`, `run_wrap_error_test`) so all scenarios share consistent logging and error handling.
- Builds special artifacts on demand, notably shared objects from `data.S` plus generated `.s` files through `asm_to_so()`.
- Dispatches into the requested test buckets, each of which invokes C executables or shell helper scripts with known fixtures and expectations.
- Runs Python tests only when the pylibfdt module is available and the environment is configured accordingly.

## Dependencies
- Sources `testutils.sh` for PASS/FAIL helpers.
- Calls numerous binaries and scripts from the listed tests directory, including `dtc`, `fdtget`, `fdtput`, `fdtdump`, `fdtoverlay`, `dtc-checkfails.sh`, `dtc-fails.sh`, `dtc-fatal.sh`, and `pylibfdt_tests.py`.
- Assumes the generated DTB fixtures and compiled test executables exist in the working/build directory.

## Integration Points
- This is the runtime hub that ties together nearly every listed test source file.
- It is called by both `Makefile.tests` and `meson.build`, so it forms the common behavior layer across build systems.
- It explicitly references fixtures such as `data.S`, `lorem.txt`, the shell helper scripts, and the Python suite.

## Risks
- The script is long and contains many hard-coded scenario invocations, so coverage drift is easy if new tests are added without wiring them into the right bucket.
- Some branches depend on host tooling (`cc`, `python3`, optional valgrind, shared-library support), so failures can be environmental rather than semantic.
- Because many checks compare stdout/stderr text exactly, tool diagnostic wording changes can break tests even if underlying behavior is still correct.

## Test/Build Signals
- listed in `tests/Makefile.tests`.
- Build and test coverage comes from this file wiring binaries, fixtures, and harness invocations together rather than from its own executable output.
