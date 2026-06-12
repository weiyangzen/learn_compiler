# Research: sources/autoconf/bootstrap

## Purpose

`bootstrap` prepares an Autoconf Git checkout for building without relying on an already installed Autoconf to generate `configure`. It recreates the effect of `autoreconf -i`, but first assembles a temporary “bootstrap Autoconf” from the source tree’s own templates and libraries.

## Important APIs/Data Structures

The script’s key variables are `ACLOCAL`, `AUTOMAKE`, `M4`, `PERL`, `LN_S`, `BOOTSTRAP_SHELL`, `M4_DEBUGFILE`, `M4_GNU`, `RELEASE_YEAR`, `VERSION`, `PACKAGE_NAME`, `PACKAGE_BUGREPORT`, and `ACBOOTDIR`. The primary helper function is `dosubst`, which performs `config.status`-style substitutions from an input template into a file under the temporary bootstrap tree. `run` is a thin verbose wrapper around command execution.

## Control Flow

The script starts by enabling strict shell modes, normalizing the environment and locale, and parsing `--force` and repeated `--verbose` options. It resolves tool choices, rewrites `PERL` to an absolute executable path for use in shebangs, and selects a bootstrap shell override for DJGPP. It then validates GNU M4 by version and detects which debug-related flags the installed M4 supports. Next it extracts release metadata from `configure.ac` and computes `VERSION` with `build-aux/git-version-gen`; missing metadata is fatal. It creates a temporary bootstrap root, symlinks selected library subdirectories into it, and uses `dosubst` to generate `bin/autoconf`, `bin/autom4te`, `lib/autom4te.cfg`, and `lib/autoconf_version.m4`. After exporting `AUTOCONF` and `AUTOM4TE` pointing into that temporary tree, it runs `aclocal`, the just-built `autoconf`, and `automake --add-missing --copy` in that exact order. Finally, it removes the temporary bootstrap tree.

## Dependencies

The script requires an installed `aclocal`, `automake`, GNU M4, Perl, standard POSIX shell utilities, `realpath`, `mktemp`, `sed`, and `build-aux/git-version-gen`. It also depends on specific source files such as `configure.ac`, `bin/*.in`, `lib/autom4te.in`, and `lib/autoconf_version.in`.

## Integration Points

`bootstrap` is the unconfigured-tree recovery path alluded to by `GNUmakefile` and `cfg.mk`. It consumes the same templates later used by normal build rules, but uses them much earlier to create a minimal self-hosting Autoconf. Its output is the generated configure/build-system artifacts that let ordinary `./configure` and `make` proceed.

## Risks

The script is sensitive to host tool availability and versions, especially GNU M4. Because it deliberately substitutes metadata into temporary executables, incorrect parsing of `configure.ac` or a broken `git-version-gen` result can poison the entire bootstrapping process. Temporary-directory cleanup happens only at the end, so abrupt interruption can leave residue. The order `aclocal` then source-built `autoconf` then `automake` is called out as critical.

## Test/Build Signals

Successful bootstrap creates no persistent output under the temporary `ACBOOTDIR`, regenerates build-system files in the source tree, and exits cleanly after `aclocal`, `autoconf`, and `automake` succeed. Failure modes are explicit for too-old M4, missing metadata, and bad command-line usage. Verbose mode also exposes the exact generated files and commands, which is useful for diagnosing build-host issues.
