# Research: sources/autoconf/configure.ac

## Purpose
This `configure.ac` is the top-level build configuration for GNU Autoconf itself. It defines package metadata, probes host shell and filesystem behavior, discovers required build tools, initializes the test suite, and declares the generated outputs that `configure` must produce.

## Important APIs/Data Structures
Key macros are `AC_INIT`, `AC_CONFIG_SRCDIR`, `AM_INIT_AUTOMAKE`, `AC_CACHE_CHECK`, `AC_SUBST`, `AC_CONFIG_TESTDIR`, `AC_PATH_PROG`, `AC_CHECK_PROGS`, `AC_CONFIG_FILES`, and `AC_OUTPUT`. The main persistent data is Autoconf cache variables such as `ac_cv_sh_working_n`, `ac_cv_unsupported_fs_chars`, `ac_cv_dir_trailing_space`, `ac_cv_perl_flock_implemented`, and `ac_cv_prog_emacs_ok`, plus substituted output variables like `SHELL_N`, `PERL`, `PERL_FLOCK`, and `RELEASE_YEAR`.

## Control Flow
The script starts with package identity and bootstrap-friendly `m4_define` values, then configures Automake and release-year substitution. It performs environment probes in phases: first shell `-n` safety, then unsupported filename characters and trailing-space directory support, then test-suite setup, then tool discovery for GNU `m4`, `help2man`, Perl, Emacs, grep/sed/awk, and `make`. The tail declares output links and files, runs `AC_OUTPUT`, and conditionally prints beta-status text when the package version contains a prerelease suffix.

## Dependencies
This file depends on core Autoconf macros, Automake macros, the `AB_INIT` macro family, and the Autotest macro `AC_CONFIG_TESTDIR`. It executes external tools including `build-aux/git-version-gen`, candidate shells, `perl`, `emacs`/`xemacs`, `m4`, `help2man`, `expr`, `grep`, `sed`, and `awk`.

## Integration Points
It generates `Makefile`, `tests/atlocal`, `GNUmakefile` via `AC_CONFIG_LINKS`, and `lib/autoconf_version.m4` from `lib/autoconf_version.in`. The bug-report address is intentionally duplicated here and in `Autom4te::Config`. Test-suite integration is explicit through `AC_CONFIG_TESTDIR([tests])`.

## Risks
Several probes are intentionally platform-specific and encode historical shell, filesystem, and editor quirks, so maintenance risk is concentrated in compatibility logic rather than feature code. Tool discovery is strict for Perl and assumes executable probing is trustworthy on the build host. The metadata extraction comments indicate bootstrap scripts parse this file textually, so harmless-looking formatting edits can break release tooling.

## Test/Build Signals
The strongest signals are the cache checks and `AC_MSG_*` probes, which show what the build expects from the host. `build-aux/git-version-gen` feeds the package version, `AC_RUN_LOG` is used for the Emacs byte-compilation check, and successful configure generation should emit substitutions for shell, Perl, and filesystem capability variables.
