# Research: sources/bison/bootstrap-funclib.sh

## Purpose
Shared shell library implementing the real bootstrap, autopull, autogen, version checks, gnulib acquisition, and translation-update logic.

## Important APIs/Data Structures
Prominent macros/variables: `AC_INIT`, `AC_CONFIG_AUX_DIR`, `LT_INIT`, `AC_PROG_LIBTOOL`, `AM_PROG_LIBTOOL`, `AM_GNU_GETTEXT_VERSION`. Named shell/Perl/Python entry points visible in this file include `warnf_()`, `warn_()`, `die()`, `bootstrap_option_hook()`, `bootstrap_print_option_usage_hook()`, `bootstrap_post_pull_hook()`, `bootstrap_post_import_hook()`, `bootstrap_epilogue()`.

## Control Flow
Defines reusable shell functions for option parsing, prerequisite/version checks, gnulib checkout/update, translation refresh, VC ignore management, and autogen/bootstrap orchestration. `autopull()` handles phase-1 network-facing work such as gnulib setup, optional bootstrap self-upgrade, and `.po` refreshes. `autogen()` performs the local generation phase, wiring gnulib imports, gettext/autotools regeneration, ignore-file maintenance, and final bootstrap epilogue hooks.

## Dependencies
Uses external tools such as `git`, `autoconf`, `automake`, `perl`, `wget`, `sha1sum`, and gettext-related utilities depending on enabled phases.

## Integration Points
Bison bootstrap/build infrastructure. Exposed integration symbols include `AC_INIT`, `AC_CONFIG_AUX_DIR`, `LT_INIT`, `AC_PROG_LIBTOOL`, `AM_PROG_LIBTOOL`, `AM_GNU_GETTEXT_VERSION`. This library is the central integration seam for `bootstrap`, `autogen.sh`, and `autopull.sh`; package-local hooks override its default behavior through `bootstrap.conf`.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts. The script mixes network access, VCS mutation, file rewriting, and self-upgrade logic, so partial failures can leave working trees or gnulib checkouts in inconsistent states. Version/probe heuristics depend on many third-party tool output formats; packaging changes can silently break prerequisite detection. Its broad surface area means small edits can affect `bootstrap`, `autopull.sh`, and `autogen.sh` simultaneously.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks. Artifact signal: uses direct file-existence assertions on generated outputs. Build signal is mostly indirect: these scripts are validated by successful bootstrap/autogen flows rather than by embedded self-tests in this file.
