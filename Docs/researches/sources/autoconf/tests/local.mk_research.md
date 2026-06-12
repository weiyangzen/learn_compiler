# Research: sources/autoconf/tests/local.mk

## Purpose

`tests/local.mk` is the Autoconf test-suite make fragment. It defines how wrappers, package metadata, generated `.at` files, the `testsuite` script, and maintainer-specific test checks are built and cleaned.

## Important APIs/data structures

- Distribution and generated-file variables: `EXTRA_DIST`, `DISTCLEANFILES`, `CLEANFILES`, `MAINTAINERCLEANFILES`.
- Wrapper-related state: `wrappers`, `edit_wrapper`, `tests/wrapper.in`.
- Test-suite state: `TESTSUITE_GENERATED_AT`, `TESTSUITE_HAND_AT`, `TESTSUITE_EXTRA`, `TESTSUITE_AT`, `TESTSUITE`, `AUTOTESTFLAGS`, `AUTOTEST`, `run_testsuite`.
- Generation inputs: `AUTOCONF_FILES` and `tests/mktests.stamp`.
- Major targets: `tests/package.m4`, wrapper targets, `tests/testsuite`, `check-local`, `installcheck-local`, `clean-local`, `maintainer-check`, `maintainer-check-posix`.

## Control flow

The file first declares distributed support files, then generates `tests/package.m4` from package metadata. It builds `tests/wrapper.in` through `autom4te` in M4sh mode and instantiates wrapper scripts via `sed`. For the actual test suite, it combines hand-written `.at` files, generated `.at` files, and `lib/autotest/autotest.m4f` to produce `tests/testsuite`.

Generated test fragments are handled through a stamp rule: `tests/mktests.pl` scans selected Autoconf macro files and emits `.at` cases, while a guard rule regenerates them if an individual output file was removed. Cleanup and check rules then use `run_testsuite`, with special handling for `distclean` races and for rerunning the suite under `POSIXLY_CORRECT`.

## Dependencies

- Build tools: `make`, `sed`, `perl`, shell utilities.
- Autoconf tooling: `$(MY_AUTOM4TE)` with `--language=M4sh` and `--language=autotest`.
- Inputs from the broader tree: `lib/m4sugar/m4sh.m4f`, `lib/autotest/autotest.m4f`, `config.status`, and many `tests/*.at` files.

## Integration points

- Included from the project's main Automake setup to attach Autoconf-specific tests to ordinary `make check` and `make installcheck`.
- Invokes `tests/mktests.pl` to translate source macro definitions into automatically generated test cases.
- Creates wrapper scripts that let the suite exercise uninstalled Autoconf tools from the build tree.

## Risks

- The test infrastructure relies on several generated intermediates; stale or partially cleaned files can create confusing failures.
- There is explicit handling for a parallel `distclean` race, which indicates the rule graph is sensitive to concurrent cleanup.
- Because generated tests are not distributed, bootstrap behavior depends on having M4/autom4te available in developer environments.

## Test/build signals

- `check-local` and `installcheck-local` are the direct test execution signals.
- `maintainer-check` and `maintainer-check-posix` add stricter environment coverage.
- `tests/mktests.stamp` and regenerated `.at` files act as generation-time signals showing whether the Perl-based test synthesizer succeeded.
