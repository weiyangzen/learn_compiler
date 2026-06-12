# Research: sources/automake/configure.ac

## Purpose
This is Automake's top-level Autoconf input, responsible for configuring installation paths, selecting the testsuite shell and compilers, validating toolchain health, and generating the final `Makefile`, `GNUmakefile` link, and `pre-inst-env`.

## Important APIs/data structures
- Configuration substitutions include `APIVERSION`, `RELEASE_YEAR`, `pkgvdatadir`, `scriptdir`, `amdir`, `automake_acdir`, `system_acdir`, `OBJEXT`, and `EXEEXT`.
- Local helper macros drive the complex logic: `_AM_INIT_BOURNE_COMPATIBLE_VAR`, `_AM_CHECK_SHELL_FEATURE`, `_AM_CHECK_CANDIDATE_SHELL`, `_AM_WRAP_MSG_ERROR`, `_AM_COMPILER_CAN_FAIL`, and `_AM_SKIP_COMP_TESTS`.
- Cache variables such as `am_cv_autoconf_installed`, `am_cv_autoconf_works`, `am_cv_autoconf_version`, and `ac_cv_AM_TEST_RUNNER_SHELL` hold expensive probe results.

## Control flow
The file starts with package identity and Automake initialization, preserves original Autoconf tool variables before `AM_INIT_AUTOMAKE`, defines API/install paths, and forces local versioned `aclocal` and `automake` via `pre-inst-env`. It then validates Perl, optional TeX/Yacc/Lex tools, performs three layers of Autoconf checks, verifies `ln`, chooses a robust shell for the testsuite through feature scoring, probes generic and GNU-family compilers with wrapper macros that downgrade missing compilers to skipped tests instead of configure failure, captures object/executable suffixes, emits `Makefile`, `GNUmakefile`, and `pre-inst-env`, and finally prints a warning banner for non-stable releases.

## Dependencies
- Requires Autoconf 2.69+ and Automake macros.
- Uses standard Autoconf probes plus `AM_RUN_LOG`, `AC_CANONICAL_HOST`, `AC_CANONICAL_BUILD`, and compiler macros.
- Integrates with the generated `pre-inst-env` script, `GNUmakefile`, and the testsuite's compiler- and shell-selection logic.

## Integration points
This file is the configuration root for nearly every other listed build artifact. `bootstrap` scrapes it for metadata, `GNUmakefile` reuses `config.status` derived from it, and tests under `contrib/t` and `t/` rely on the shell/compiler choices and substitutions it exports.

## Risks
- The shell-selection code is unusually custom and writes temporary probe scripts; regressions there can strand the testsuite even when the package itself would build.
- Compiler probes deliberately override Autoconf failure paths; that keeps configuration lenient but makes it easy to miss accidental compiler regressions unless tests clearly report skipped coverage.
- The file contains hand-maintained copied compiler candidate lists from Autoconf; drift from upstream can reduce tool detection quality.

## Test/build signals
- Positive signals include successful Autoconf smoke tests, a selected `AM_TEST_RUNNER_SHELL`, and populated compiler variables or explicit skip notices.
- Generated outputs are `Makefile`, `GNUmakefile` as a config link, and executable `pre-inst-env`.
- Non-stable package versions emit a post-`AC_OUTPUT` warning banner unless `--quiet` is used.
