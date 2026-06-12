# Research: sources/automake/t/extra-dist-vpath-dir.sh

## Purpose
Check to make sure EXTRA_DIST can contain a directory from $buildir. From Dean Povey.

## Important APIs/Data Structures
- key `Makefile.am` assignments: `EXTRA_DIST=foo`
- explicit make targets/rules: `foo`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `EXTRA_DIST` and defines helper targets like `foo`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE distdir`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
