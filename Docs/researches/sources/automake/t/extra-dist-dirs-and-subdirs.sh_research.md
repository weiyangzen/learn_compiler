# Research: sources/automake/t/extra-dist-dirs-and-subdirs.sh

## Purpose
Check to make sure EXTRA_DIST can contain a directory or a subdirectory, in $(builddir) or $(srcdir).

## Important APIs/Data Structures
- key `Makefile.am` assignments: `EXTRA_DIST=foo/bar baz foo2/bar2 baz2`
- explicit make targets/rules: `check`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `EXTRA_DIST` and defines helper targets like `check`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE check`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.

## Risks
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
