# Research: sources/automake/contrib/t/parallel-tests-html.sh

## Purpose
This test validates non-recursive `check-html` and `recheck-html` behavior for Automake's parallel-tests harness.

## Important APIs/data structures
- Uses `test-init.sh` helpers and tool variables.
- Imports `contrib/check-html.am` into a synthetic `Makefile.am`.
- Creates three tests with different outcomes and a generated `check_SCRIPTS` prerequisite `bla`.

## Control flow
The script first finds a usable `rst2html`, copies `check-html.am`, writes a simple `Makefile.am` and three test scripts, bootstraps with `$ACLOCAL`, `$AUTOCONF`, and `$AUTOMAKE -a`, then runs `./configure`. It verifies that `make check-html` creates `mylog.html` and `bla`, that `clean` removes them, that `check-html` and `recheck-html` still generate HTML when only passing tests are selected, that individual `foo.html`, `bar.html`, and `baz.html` pages can be built from existing logs, that `mostlyclean` removes all HTML, and that `recheck-html` does not rerun tests unnecessarily.

## Dependencies
- Requires `rst2html`, Autotools, the shell test harness, and `contrib/check-html.am`.

## Integration points
This is the focused non-recursive counterpart to `parallel-tests-html-recursive.sh`. It validates how the contributed HTML-reporting extension plugs into Automake's parallel test log files and rerun behavior.

## Risks
- HTML-report generation depends on existing log files in some cases, so changes in harness log naming or retention will break the expectations.
- Like the recursive test, the content checks are regex based and somewhat presentation-sensitive.

## Test/build signals
- Main signals are creation of `mylog.html`, individual per-test HTML pages, preservation or omission of `.log` files under `recheck-html`, and proper cleanup under `clean`/`mostlyclean`.
