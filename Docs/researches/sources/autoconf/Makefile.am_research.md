# Research: sources/autoconf/Makefile.am

## Purpose

`Makefile.am` is the top-level Automake definition for building, testing, cleaning, and distributing Autoconf. It defines the package’s distributed assets, generated support files, included local make fragments, ChangeLog generation strategy, version-file handling, and optional Perl coverage workflows.

## Important APIs/Data Structures

Important build variables include `ACLOCAL_AMFLAGS`, `EXTRA_DIST`, `MOSTLYCLEANFILES`, and `BUILT_SOURCES`. The `edit` variable is a long `sed` substitution pipeline reused by subordinate fragments to instantiate scripts from `.in` templates. `gen_start_date` bounds generated ChangeLog history. `custom_MAKEINFOFLAGS` and `OMIT_TRAILING_EMPTY_LINES` support `INSTALL` generation. `PERL_COVERAGE_DB`, `PERL_COVERAGE_FLAGS`, and `PERL_COVER` parameterize coverage targets. The file also defines phony targets such as `gen-ChangeLog`, `check-coverage`, and `clean-coverage`.

## Control Flow

Automake expands this file into a generated `Makefile.in`, then the runtime build follows the rules defined here. If `MAKE_CASE_SENSITIVE` is true, the `INSTALL` file is rebuilt from `doc/install.texi` via `makeinfo` and a cleanup `sed` pass. `ChangeLog` is given a dummy bootstrap rule for early tree setup, while `gen-ChangeLog` conditionally replaces it with Git-derived history during `dist-hook`. The file always materializes `$(top_srcdir)/.version` as a built source and writes `.tarball-version` into the distribution directory during `dist-hook`. On `distclean-local`, it removes VPATH symlinks and the dummy `ChangeLog` if it still contains only `dummy`. It then includes `bin/local.mk`, `doc/local.mk`, `lib/local.mk`, `man/local.mk`, and `tests/local.mk`, which expand the concrete subcomponent rules. Coverage targets create a `Devel::Cover` database, rerun `make check` under `PERL5OPT`, and then render a report.

## Dependencies

The file depends on Automake, Autoconf substitutions, `makeinfo`, `sed`, Git for generated ChangeLogs, and Perl tooling for coverage. It includes `lib/freeze.mk` and multiple `local.mk` fragments, so the complete build graph depends on those included files. The coverage path requires `Devel::Cover` and the `cover` executable. Distribution-version logic depends on `GNUmakefile` cooperating with `build-aux/git-version-gen`.

## Integration Points

This file is the top-level coordination point for the package. It feeds the `edit` substitution command to script-generation rules in `bin/local.mk`, plugs distribution hooks into `GNUmakefile`’s version-refresh scheme, and pulls in documentation, library, manpage, and test fragment rules. The version-file comments show a deliberate contract with `build-aux/git-version-gen` and `GNUmakefile`.

## Risks

The build behavior relies on included fragments, so omissions there can silently reduce functionality. `gen-ChangeLog` is a no-op outside Git checkouts, which is acceptable for tarballs but can surprise maintainers expecting history regeneration everywhere. The versioning comments explicitly note that `.tarball-version` must not exist in normal checkouts, or `git-version-gen` will report stale data. Coverage targets assume Perl-based tests and optional tooling that may not be installed.

## Test/Build Signals

Signals include successful generation of `.version`, `INSTALL`, and distribution-time `.tarball-version`; replacement of dummy `ChangeLog` during `make dist`; and the presence or absence of the coverage database under `cover_db`. The `check-coverage-report` target explicitly fails with a diagnostic if coverage was not collected first, which provides a clear build-time health signal for that optional workflow.
