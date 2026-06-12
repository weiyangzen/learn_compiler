# Research: sources/autoconf/lib/autoconf/general.m4

## Purpose

This file is the core execution framework for Autoconf macro expansion. It defines the diversion layout used to assemble `configure`, the canonical macro-definition wrappers (`AC_DEFUN`, `AC_REQUIRE`, `AC_REQUIRE_SHELL_FN`), package initialization through `AC_INIT`, argument parsing, help/version/config.log generation, cache loading and saving, output-variable and preprocessor-definition plumbing, compiler test execution mechanics, and generic probing interfaces such as `AC_PREPROC_IFELSE`, `AC_COMPILE_IFELSE`, `AC_LINK_IFELSE`, `AC_RUN_IFELSE`, `AC_CHECK_DECL[S]`, `AC_LIBOBJ`, and `AC_COMPUTE_INT`.

## Important APIs and data structures

At the macro-system level, the key APIs are `AC_DEFUN`, `AC_DEFUN_ONCE`, `AC_BEFORE`, `AC_REQUIRE`, `AC_PROVIDE`, `AC_PROVIDE_IFELSE`, `AC_DIVERT_PUSH`, and `AC_DIVERT_POP`. The file defines a named diversion map such as `DEFAULTS`, `PARSE_ARGS`, `HELP_*`, `VERSION_*`, `SHELL_FN`, `INIT_PREPARE`, and `BODY`; those diversion names are effectively the data structure Autoconf uses to stage pieces of the final shell script.

At the configure-generation level, `AC_INIT` is the central public API. Around it sit `AC_PREFIX_DEFAULT`, `AC_PREFIX_PROGRAM`, `AC_CONFIG_SRCDIR`, `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_DISABLE_OPTION_CHECKING`, `AC_ARG_VAR`, `AC_CONFIG_AUX_DIR`, `AC_REQUIRE_AUX_FILE`, `AC_CONFIG_MACRO_DIR[S]`, `AC_CANONICAL_BUILD`, `AC_CANONICAL_HOST`, `AC_CANONICAL_TARGET`, `AC_SITE_LOAD`, `AC_CACHE_LOAD`, `AC_CACHE_SAVE`, `AC_DEFINE`, `AC_DEFINE_UNQUOTED`, `AC_SUBST`, `AC_SUBST_FILE`, `AC_MSG_*`, `AC_CHECK_FILE[S]`, `AC_CHECK_DECL`, `AC_CHECK_DECLS`, `AC_LIBOBJ`, `AC_LIBSOURCES`, and `AC_COMPUTE_INT`.

Important shell-side state includes initialization variables such as `prefix`, `exec_prefix`, `srcdir`, `cache_file`, `cross_compiling`, `ac_aux_dir`, `ac_subst_vars`, `ac_subst_files`, `ac_user_opts`, `ac_precious_vars`, `ac_configure_args`, `LIBOBJS`, `LTLIBOBJS`, and `confdefs.h`. Cache variables use the `ac_cv_*` naming convention, while precious environment snapshots use paired `ac_env_*` and `ac_cv_env_*` values.

## Control flow

The file's top-level control flow is encoded in `AC_INIT`. During M4 expansion, `AC_INIT` installs pattern restrictions, initializes M4sh, computes package metadata, seeds default shell variables, emits argument parsing code, validates source directory layout, sets up help and version handlers, opens `config.log`, initializes cleanup traps and `confdefs.h`, then switches the active language to C. All of that is staged through diversions so code discovered late can still be emitted early in the generated script.

At configure runtime, the generated script starts by parsing command-line options using the shell emitted by `_AC_INIT_PARSE_ARGS`. That code normalizes directory options, environment assignments, `--enable`/`--with` feature toggles, cross-compilation aliases, and silence/verbosity settings. `_AC_INIT_PREPARE` then records the command line, installs exit traps, initializes cache/debug helpers, creates `confdefs.h`, and loads site and cache files. From there, the body of later macros runs on top of a common test harness.

That harness is the other major control-flow system in the file. `_AC_RUN_LOG`, `_AC_DO`, and related helpers centralize command logging into `config.log`. `AC_PREPROC_IFELSE`, `AC_COMPILE_IFELSE`, `AC_LINK_IFELSE`, and `AC_RUN_IFELSE` each synthesize a shell function with `AC_REQUIRE_SHELL_FN`, materialize a `conftest` program, execute the appropriate compiler or runner command, log failures, and clean up artifacts. Higher-level checks elsewhere in Autoconf are built on these four macros.

The file also contains one-shot setup and normalization paths for build metadata. `AC_ARG_VAR` records precious variables and causes `_AC_ARG_VAR_STORE` and `_AC_ARG_VAR_VALIDATE` to compare current environment values against cached ones. `AC_REQUIRE_AUX_FILE` and `_AC_INIT_AUX_DIR` search candidate directories for `config.sub`, `config.guess`, `install-sh`, and similar helpers. `AC_CACHE_SAVE` serializes `ac_cv_*` variables back to the cache file, while `AC_LIBOBJ` and `_AC_LIBOBJS_NORMALIZE` turn replacement requests into `LIBOBJS`/`LTLIBOBJS` entries suitable for Makefile generation.

## Dependencies

`general.m4` sits near the center of the Autoconf stack and depends on M4sugar/M4sh primitives such as `m4_define`, `m4_copy`, `m4_divert_*`, `AS_INIT`, `AS_PREPARE`, `AS_IF`, `AS_CASE`, `AS_ECHO`, `AS_MESSAGE`, `AS_FUNCTION_DESCRIBE`, `AS_LITERAL_WORD_IF`, and many identifier or quoting helpers. Other Autoconf language files, including the Fortran support in `fortran.m4`, rely on the abstractions defined here rather than reimplementing shell-generation logic themselves.

External dependencies are the shell and the standard Unix toolchain typically available during configuration: `sed`, `expr`, `pwd`, `ls`, `sort`, `mv`, `rm`, `diff`, `cat`, and compiler/preprocessor commands supplied by language backends. Canonical-system detection additionally depends on auxiliary scripts such as `config.sub` and `config.guess`.

## Integration points

This file is the integration hub for almost every other Autoconf macro file. Language-specific libraries call into its compiler-test APIs, cache APIs, substitution APIs, and message APIs. User `configure.ac` files interact with it directly via `AC_INIT`, option macros, output variable macros, and generic tests. Autoheader consumes the `AH_TEMPLATE` traffic triggered through `AC_DEFINE` usage, while Automake- and Libtool-style builds consume the `LIBOBJS`, `LTLIBOBJS`, and substitution variable outputs.

It also integrates user input, project metadata, and host-system identity into a single generated shell program. `AC_ARG_ENABLE`, `AC_ARG_WITH`, and `AC_ARG_VAR` connect user flags and environment values to configure-time behavior; `AC_CANONICAL_*` connects helper scripts to normalized build/host/target triplets; and `AC_CACHE_*` connects repeated runs through persisted results.

## Risks

Because this file defines the skeleton of generated `configure` scripts, defects here have project-wide blast radius. Diversion ordering mistakes can place shell fragments before required definitions or after their point of use. Quoting mistakes are particularly dangerous: this file spends significant effort avoiding accidental M4 expansion, malformed shell quoting, or unsafe `eval` behavior, and regressions in those areas can become arbitrary configure-time failures or command injection hazards.

Option parsing is another high-risk area. `_AC_INIT_PARSE_ARGS` supports historical abbreviations, environment assignments, and feature toggles, so behavioral changes can break long-standing user workflows. Cache handling is similarly delicate: stale or inconsistent precious variables intentionally stop configuration because the resulting build could be corrupted. Incorrect cache serialization or validation would either mask real mismatches or create needless rebuild friction.

Compiler-test wrappers also carry portability risk. They create and remove `conftest*` files, depend on shell semantics, and must produce useful `config.log` traces across many platforms. Cross-compilation logic is especially sensitive because `AC_RUN_IFELSE` must refuse runtime execution unless a fallback is supplied, and many higher-level probes depend on that contract.

## Test and build signals

This file is responsible for most of the visible structure in a generated configure run: `checking ...` messages, `result: ...` lines, `config.log`, `confdefs.h`, cache creation/loading notices, help/version output, and fatal diagnostics. A project using this file will expose its feature tests through the shell functions and `conftest` artifacts managed here, while build products downstream consume the emitted substitutions and preprocessor definitions.

Strong success signals include a valid `config.log`, populated `confdefs.h`, normalized `LIBOBJS`/`LTLIBOBJS`, canonicalized build/host/target variables, and correctly substituted directory and package metadata. Strong failure signals include `AC_MSG_ERROR` exits from source-directory validation, missing auxiliary files, invalid option values, environment-cache mismatches, inability to run required helper scripts, or compiler test failures reported through the common `AC_*_IFELSE` paths.
