# Research: sources/autoconf/cfg.mk

## Purpose

`cfg.mk` customizes gnulib’s generic `maint.mk` rules for the Autoconf project. It adjusts bootstrap behavior, maintainer defaults, release-announcement metadata, file-fetching hooks, copyright updates, and check exclusions.

## Important APIs/Data Structures

Important variables include the exported `PATH` override pointing at `tests/`, `_autoreconf`, `manual_title`, `gnulib_dir`, `bootstrap-tools`, announcement mailing variables, `local-checks-to-skip`, `update-copyright-env`, `old_NEWS_hash`, and `GNUPLOADFLAGS`. It also defines the `fetch`, `update-copyright`, and `update-release-year` phony targets. The many `exclude_file_name_regexp--...` assignments act as policy data for inherited maintainer syntax checks.

## Control Flow

This file is not executed standalone; it is `-include`d by `GNUmakefile` before `maint.mk` logic is finalized. Its variable assignments change how inherited maintainer targets behave. The `fetch` target runs `build-aux/fetch.pl` against the top source directory. `update-release-year` computes the year from `UPDATE_COPYRIGHT_YEAR` or `date +%Y`, then edits `configure.ac` in place; the `update-copyright` target depends on it. Other assignments influence announcement generation, skipped syntax checks, release upload flags, and file exclusions.

## Dependencies

`cfg.mk` depends on GNU Make include semantics, `maint.mk`, and Autoconf’s source-tree layout. Its explicit commands require Perl, `date`, and `sed`. The custom `PATH` export assumes test helper binaries under `tests/` should shadow system tools where relevant.

## Integration Points

This file is the package-specific layer between Autoconf and shared GNU maintainer infrastructure. `GNUmakefile` includes it to override `_autoreconf` and other defaults. It calls into `build-aux/fetch.pl`, influences `announce-gen` through mailing-list variables, and configures `gnupload` behavior through `GNUPLOADFLAGS`.

## Risks

Because it modifies inherited maintainer policy, subtle variable changes can affect many maintenance targets at once. The `PATH` override is powerful and can change which helper binaries are executed. `update-release-year` edits `configure.ac` directly and assumes the `RELEASE_YEAR=` assignment remains in the expected format. The long skip list for checks can also hide regressions if it grows without review.

## Test/Build Signals

Signals include `make fetch` successfully updating imported files, maintainer release targets using the expected announcement recipients and symlink behavior, and `update-release-year` modifying `configure.ac` to the current or overridden year. Another important signal is that inherited maintainer checks respect the declared skip list and filename-exclusion regexes.
