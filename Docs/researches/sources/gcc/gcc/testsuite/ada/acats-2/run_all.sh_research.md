# Research: sources/gcc/gcc/testsuite/ada/acats-2/run_all.sh

## Purpose
This script orchestrates an ACATS-2 run with GNAT: it builds support files, compiles helper C objects, chooses Ada language flags, runs individual tests, and writes `acats.sum` and `acats.log`.

## Important APIs/data structures
- Helper shell functions `display*`, `log`, `as_fn_arith`, `target_gnatchop`, `target_gnatmake`, `target_gcc`, `target_run`, `clean_dir`, and `find_main` encapsulate repeated behavior.
- Key mutable state includes `dir`, `dir_support`, `GCC`, `EXTERNAL_OBJECTS`, per-test `extraflags`, and global counters `glob_countn`, `glob_countok`, `glob_countu`, and `failed`.
- Support artifacts include generated `MACRO.DFS`, `TSTTESTS.DAT`, copied `.c` helpers, and compiled support objects under `support/`.

## Control flow
The script validates out-of-tree execution, records configuration details, and either reuses a parallel-run support area or builds one locally. Support generation computes target address width via `impbit`, derives integer bounds and a safe assembler `nop`, substitutes those values into template files, native-builds helper programs like `macrosub` and `widechr`, and compiles C helpers. Test execution then iterates chapters and test stems, decides extra language-check flags, chops source bundles, selects external C objects for interop cases such as `cxb3004`, `cxb3006`, and `cxb3013`, builds the Ada main, runs it through `expect`, classifies PASS/FAIL/UNSUPPORTED, and prints a summary.

## Dependencies
It depends on the object-tree GNAT tools (`xgcc`, `gnatmake`, `gnatbind`, `gnatlink`, `gnatchop`), DejaGnu `EXPECT`, shell utilities (`sed`, `grep`, `sort`, `comm`, `tail`, `wc`, `expr`, `sync`), and the ACATS support/test directories.

## Integration points
`run_acats.sh` hands execution to this script after environment setup. The script in turn integrates Ada support templates, host-side preprocessors, helper C sources under `tests/cd` and `tests/cxb`, and DejaGnu's `run_test.exp`. The `EXTERNAL_OBJECTS` switchboard is the main connection between specific Ada tests and their companion C implementations.

## Risks
The runner mixes host and target tools, so path contamination or wrong wrapper usage can miscompile support utilities. Its ad hoc main-file discovery and filename-driven object selection are also brittle: naming changes in ACATS sources can silently break builds. Since `widechr` and `cd300051.c` are special-cased only here, this ACATS-2 generation has extra preprocessing assumptions not shared by later suites.

## Test/build signals
The script produces `acats.sum` and `acats.log`, reports configuration and support-generation failures explicitly, and ends with pass/fail/unsupported counts. Successful compilation of support C code and the presence of `PASS:` lines for each test are the core operational signals.
