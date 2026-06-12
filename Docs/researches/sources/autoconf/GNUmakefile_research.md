# Research: sources/autoconf/GNUmakefile

## Purpose

`GNUmakefile` is the maintainer-oriented GNU Make entrypoint for the Autoconf source tree. It layers generated package rules from `Makefile`, local maintainer customizations from `cfg.mk`, and shared maintenance rules from `maint.mk`, while also handling version-string refreshes and guarding users from invoking `make` before `./configure`.

## Important APIs/Data Structures

The file is declarative rather than procedural, so its key “APIs” are variables and phony targets. `_gl-Makefile` detects whether a configured `Makefile` exists. `ALL_RECURSIVE_TARGETS` aggregates recursive targets from Automake and package-local additions. `_build-aux` and `_autoreconf` are overridable tool-location and refresh hooks. `_have-git-version-gen`, `_is-dist-target`, `_is-install-target`, and `_curr-ver` drive version freshness checks using `build-aux/git-version-gen`. The `_version` phony target removes `autom4te.cache` and `.version`, reruns autoreconf, and rebuilds `Makefile`.

## Control Flow

Evaluation splits immediately on whether `Makefile` exists. In a configured tree, GNU Make exports reproducible `TAR_OPTIONS`, includes `Makefile`, optionally includes `cfg.mk`, then includes `maint.mk`. For dist and install targets at top-level make recursion, it computes the current version via `git-version-gen` and compares it to `$(VERSION)`. If the version is stale, install targets emit warnings while dist-like targets trigger `_version`, which reruns autoreconf and regenerates `Makefile`. In an unconfigured tree, it sets `.DEFAULT_GOAL` to `abort-due-to-no-makefile`, optionally lets `cfg.mk` override that default, includes `maint.mk`, and forces any requested goal through the diagnostic target unless some other default goal was supplied. The tail of the file disables parallel execution when multiple recursive goals are requested together.

## Dependencies

It depends on GNU Make features such as `wildcard`, conditional blocks, `include`, `.DEFAULT_GOAL`, and `.NOTPARALLEL`. Runtime tool dependencies include `autoreconf`, the script named by `_build-aux/git-version-gen`, and whatever `maint.mk` and `cfg.mk` require. It also assumes generated `Makefile` variables such as `VERSION`, `srcdir`, and recursive target sets are available after inclusion.

## Integration Points

`GNUmakefile` is the bridge between configured build rules and maintainer-only workflows. It integrates with `cfg.mk` for package overrides, with `maint.mk` for generic GNU maintenance targets, and with `build-aux/git-version-gen` plus `.tarball-version` and `.version` for version management. Its warnings around `make install` explicitly coordinate with the `Makefile.am` logic that materializes `.version`.

## Risks

The version refresh logic runs only for selected dist and install goals, so custom maintainer goals that need fresh version metadata must opt in separately. The file assumes GNU Make semantics; non-GNU `make` will not honor these includes and conditionals. Automatic autoreconf on dist-like goals can be expensive and can surprise users if local tool versions differ. The `abort-due-to-no-makefile` path only helps if `cfg.mk` does not replace the default goal with its own bootstrap action.

## Test/Build Signals

Visible signals include the explicit failure message when `Makefile` is missing, warnings when `$(VERSION)` disagrees with `git-version-gen`, and successful regeneration through `_version`. Reproducible tarball intent is signaled by exported `TAR_OPTIONS`. Correct integration also depends on recursive-target serialization via `.NOTPARALLEL` when multiple recursive goals are invoked together.
