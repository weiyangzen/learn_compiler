# Research: sources/automake/contrib/t/parallel-tests-html-recursive.sh

## Purpose
This shell test validates recursive `check-html` behavior for the parallel-tests harness, including generated HTML summaries, per-test HTML pages, subdirectory coverage, and cleanup semantics.

## Important APIs/data structures
- Uses testsuite helpers from `test-init.sh`, notably `fatal_`, `skip_all_`, and tool variables like `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, and `$MAKE`.
- Imports `contrib/check-html.am` into synthetic top-level and nested `Makefile.am` files.
- Creates several test scripts plus generated `check_SCRIPTS` and `nodist_check_DATA` artifacts to ensure HTML targets trigger prerequisite creation.

## Control flow
The script first locates an `rst2html` implementation, copies `check-html.am`, appends recursive targets to `configure.ac`, and writes top-level and nested `Makefile.am` files. It creates tests that pass, skip, fail, and emit logs across `sub/more`, bootstraps the package with Autotools, runs `./configure`, and then exercises `make check-html`, `make clean`, individual `foo.html`/`bar.sh.html`/nested `sh.html` and `test.html` targets, `make mostlyclean`, and `make distcheck`, checking for expected HTML contents and cleanup at each step.

## Dependencies
- Requires `rst2html` or equivalent, Autoconf, Automake, the parallel-tests harness, and `contrib/check-html.am`.
- Depends on the shell test harness from `test-init.sh`.

## Integration points
This test covers the contributed `check-html` extension in recursive builds and verifies interaction with generated test logs, nested directories, `check_SCRIPTS`, and `check_DATA` prerequisites.

## Risks
- Availability and naming of `rst2html` vary across systems, so the test can be skipped for environment reasons unrelated to Automake.
- The assertions are output-file and regex based; cosmetic HTML changes can cause brittle failures.
- Recursive target behavior is more complex than the non-recursive variant and may hide ordering issues.

## Test/build signals
- Expected signals include `mylog.html`, `sub/more/test-suite.html`, generated helper files `bla` and `x.txt`, correct HTML content extraction, and cleanup removal under `clean` and `mostlyclean`.
- `distcheck` is the end-to-end confidence signal.
