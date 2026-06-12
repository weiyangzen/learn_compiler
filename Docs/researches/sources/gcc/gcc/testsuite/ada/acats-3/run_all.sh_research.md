# Research: sources/gcc/gcc/testsuite/ada/acats-3/run_all.sh

## Purpose
This script runs the ACATS-3 Ada conformance subset against GNAT. It manages support-file generation, helper C compilation, per-test Ada builds, execution through DejaGnu, and final result accounting.

## Important APIs/data structures
- Utility functions `as_fn_arith`, `display*`, `log`, `target_gnatchop`, `target_gnatmake`, `target_gcc`, `target_run`, `clean_dir`, and the revised `find_main` implement most reusable behavior.
- Global state includes `dir_support`, `EXTERNAL_OBJECTS`, per-test `extraflags`, and aggregate counters for expected passes, failures, and unsupported tests.
- The `EXTERNAL_OBJECTS` dispatch table grows beyond ACATS-2 to include `cxb30170.o` and `cxb30230.o`.

## Control flow
The runner records toolchain configuration, optionally sets up shared support for parallel jobs, generates support files by compiling and running `impbit`, substitutes target-dependent values into templates, copies helper C sources, host-builds `macrosub`, compiles all helper C objects with the target compiler, and then iterates through requested chapters and tests. For each test it decides language/runtime flags, discovers the main Ada source with a more precise filename search than ACATS-2, selects any external C objects, builds with `gnatmake`, executes via `run_test.exp`, scans logs for ACATS pass markers, and updates the summary counters.

## Dependencies
It depends on the GNAT tools built in the object tree, standard shell utilities, `expect`, and the ACATS-3 support and test directories. It no longer requires the `widechr` preprocessing path present in ACATS-2.

## Integration points
This is the operational hub for ACATS-3. It consumes the environment from `run_acats.sh`, builds helper objects under `tests/cd` and `tests/cxb`, and maps specific stems like `cxb3017` and `cxb3023` to their corresponding C files for Ada/C interoperability cases.

## Risks
Like the other ACATS runners, it is sensitive to filename conventions and tool/environment separation. The shift to `-gnat2005` changes the expected Ada language mode, so mistakenly running the wrong generation script could produce misleading failures even when the helper C code is identical to another generation.

## Test/build signals
The script emits `acats.log` and `acats.sum`, reports explicit failures during support generation or C compilation, and prints final pass/failure totals. Clean execution with expected `PASS:` lines and no support-generation aborts is the principal signal.
