# Research: sources/autoconf/maint.mk

## Purpose

`maint.mk` is a large, reusable maintainer-oriented Makefile fragment derived from the gnulib maintainer framework. In this repository it centralizes syntax checks, release automation, coverage generation, documentation publishing, translation refresh helpers, and related project hygiene rules.

## Important APIs/data structures

- Core variables and helpers: `VC_LIST`, `VC_LIST_EXCEPT`, `release-type`, `url_dir_list`, `NEWS_file`, `local-check`.
- Dynamic syntax-check framework: `syntax-check-rules`, `sc_m_rules_`, `sc_z_rules_`, and the parameterized shell macro `_sc_search_regexp`.
- Prominent target families:
  - Hygiene: `syntax-check` and many `sc_*` rules.
  - Release flow: `alpha`, `beta`, `stable`, `release`, `release-prep`, `release-commit`, `upload`.
  - VCS/submodule checks: `no-submodule-changes`, `public-submodule-commit`, `vc-diff-check`.
  - Documentation/coverage: `web-manual`, `web-manual-update`, `coverage`.
  - Auxiliary maintenance: `refresh-po`, `indent`, `update-copyright`, `refresh-gnulib-patches`.
- Most state is expressed as Make variables and shell fragments rather than standalone scripts. `_sc_search_regexp` is the most important reusable control structure.

## Control flow

The file starts by defining helper variables, version/release metadata, and VCS file filtering rules. It then discovers `sc_*` rules dynamically from `maint.mk` and optional `cfg.mk`, wraps them with timing helpers, and assembles `syntax-check` from the enabled subset. `_sc_search_regexp` acts as a mini-engine for many syntax rules: it validates parameters, selects file lists, optionally filters by content, then enforces prohibit/require patterns and exits with a caller-supplied message.

The release path is layered: `release` resolves the version and dispatches to `alpha`, `beta`, or `stable`; those targets run local checks, writable-file checks, submodule checks, `news-check`, `distcheck`, `dist`, release-prep hooks, and finally emit upload instructions. Separate blocks handle post-release bookkeeping, coverage rebuilds, GNU web manual publication, translation refresh, and indentation support.

## Dependencies

- Toolchain commands: `make`, `git`, `grep`, `sed`, `awk`, `perl`, `gzip`, `find`, `xargs`, `lcov`, `genhtml`, and various shell utilities.
- Repository helper scripts under `$(_build-aux)` such as `vc-list-files`, `gnupload`, `do-release-commit-and-tag`, `gendocs.sh`, `gnu-web-doc-update`, and other syntax-check helpers.
- Optional `cfg.mk` overrides and gnulib checkout/submodule state.

## Integration points

- Meant to be included by project makefiles and customized via `cfg.mk` variables rather than forked wholesale.
- Consumes package metadata (`PACKAGE`, `VERSION`, `PACKAGE_BUGREPORT`, `NEWS_file`, etc.) established by the surrounding Autoconf/Automake project.
- Connects release artifacts, VCS state, tests, and documentation generation into one maintainer workflow.

## Risks

- The file assumes a fairly GNU-centric environment; portability to non-GNU userlands depends on the exact tool versions installed.
- Many rules are driven by shell pipelines and `xargs`, so unusual filenames or environment overrides can expose edge cases.
- Dynamic discovery of `sc_*` rules is convenient but makes behavior depend on file contents and local overrides, which increases implicitness.
- Release targets couple many side effects together, including commits, symlink creation, uploads, and NEWS editing; partial failures can leave the tree in an intermediate state.

## Test/build signals

- `syntax-check` and the many `sc_*` rules are the primary static-analysis signals.
- `check`, `distcheck`, and the release targets provide build and packaging validation.
- Coverage targets (`init-coverage`, `build-coverage`, `gen-coverage`, `coverage`) produce explicit instrumentation artifacts.
- Submodule and VCS checks surface release-readiness issues before tagging or upload.
