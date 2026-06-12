# Research: sources/automake/bootstrap

## Purpose
This shell script bootstraps an Automake checkout from VCS by generating temporary configuration modules, scripts, and test fragments before running Autoconf and Automake on the source tree.

## Important APIs/data structures
- Environment overrides are part of the script API: `AUTOCONF`, `AUTOM4TE`, `PERL`, and on DJGPP `BOOTSTRAP_SHELL`.
- Derived build metadata comes from `configure.ac`: `VERSION`, `APIVERSION`, `PACKAGE`, `datadir`, and `RELEASE_YEAR`.
- `dosubst()` is the core helper that materializes generated files from templates with a fixed substitution set.

## Control flow
The script exits on first failure, detects metadata from `configure.ac`, performs sanity checks, creates temporary `aclocal-$APIVERSION` and `automake-$APIVERSION` trees, uses `dosubst` to create `Automake/Config.pm`, `m4/amversion.m4`, and temporary `bin/aclocal.tmp` and `bin/automake.tmp`, regenerates `t/testsuite-part.am` via `gen-testsuite-part`, then runs the temporary `aclocal`, `autoconf`, and `automake` with `-Wall -Werror`. On success it removes all temporary trees and scripts.

## Dependencies
- Requires POSIX shell, Perl, Autoconf, and Autom4te.
- Reads templates from `automake-$APIVERSION/Automake/Config.in`, `m4/amversion.in`, `bin/aclocal.in`, and `bin/automake.in`.
- Invokes the Perl generator `gen-testsuite-part`.

## Integration points
This script is the implementation target called by `GNUmakefile`'s `bootstrap` rule. It creates exactly the minimal generated artifacts needed for Automake to regenerate itself without relying on an already installed Automake matching the checkout.

## Risks
- Metadata extraction from `configure.ac` is regex-based and assumes the file format stays stable enough for `sed`.
- The script hard-fails on any Autoconf or Automake warning because of `-Werror`, so newly introduced warnings anywhere in bootstrap inputs block all maintainer regeneration.
- Temporary directory layout mirrors install-time module paths; accidental path drift in the source tree will break bootstrap before configure or make can diagnose it.

## Test/build signals
- Successful regeneration of `t/testsuite-part.am`, `aclocal.m4`, `configure`, and `Makefile.in`-related outputs is the expected signal.
- Explicit failure messages exist for missing `VERSION` or `APIVERSION`.
