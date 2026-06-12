# Research: sources/autoconf/lib/autoconf/erlang.m4

## Purpose
`erlang.m4` adds Erlang/OTP support to Autoconf, covering tool discovery, language-driver integration, library/version probing, and substitution of Erlang installation paths for builds and installs.

## Important APIs/Data Structures
Important macros are `AC_ERLANG_PATH_ERLC`, `AC_ERLANG_NEED_ERLC`, `AC_ERLANG_PATH_ERL`, `AC_ERLANG_NEED_ERL`, `AC_LANG_DEFINE([Erlang], ...)`, `AC_LANG_PROGRAM(Erlang)`, `_AC_LANG_NULL_PROGRAM(Erlang)`, `_AC_LANG_IO_PROGRAM(Erlang)`, `AC_LANG_PREPROC(Erlang)`, `AC_LANG_COMPILER(Erlang)`, `AC_ERLANG_CHECK_LIB`, `AC_ERLANG_SUBST_ROOT_DIR`, `AC_ERLANG_SUBST_LIB_DIR`, `AC_ERLANG_SUBST_INSTALL_LIB_DIR`, `AC_ERLANG_SUBST_INSTALL_LIB_SUBDIR`, and `AC_ERLANG_SUBST_ERTS_VER`. Key shell/cache variables include `ERL`, `ERLC`, `ERLCFLAGS`, `ac_cv_erlang_lib_dir_*`, `ac_cv_erlang_lib_ver_*`, `ERLANG_ROOT_DIR`, and `ERLANG_ERTS_VER`.

## Control Flow
The file begins with utility discovery macros for `erlc` and `erl`, including hard-fail wrappers that `AC_MSG_ERROR` with exit code `77` when a required tool is missing. It then defines Erlang as an `AC_LANG` target by providing compile and link commands that build a `.beam` file and a shell wrapper executable. The remaining macros either warn that no separate preprocessor exists, require both compiler and interpreter for language support, or run `erl -noshell -eval ...` snippets to discover library directories, OTP versions, root/lib paths, and install destinations before caching and substituting the results.

## Dependencies
It depends on core Autoconf macros like `AC_ARG_VAR`, `AC_PATH_TOOL`, `AC_CACHE_CHECK`, `AC_SUBST`, `AS_IF`, and `AC_LANG_DEFINE`, plus `AU_DEFUN` for the obsolete `AC_LANG_ERLANG` alias. Runtime probing depends on a functioning Erlang interpreter capable of evaluating `code:*` and `erlang:system_info/1`.

## Integration Points
`autoconf.m4` includes this file, enabling downstream `configure.ac` files and `autotest.m4` to propagate `ERL`, `ERLC`, and `ERLCFLAGS` into test suites. The top-level `AC_CONFIG_TESTDIR` macro conditionally embeds Erlang tool variables only if these macros were provided.

## Risks
The "link" phase is really wrapper-script generation around `erl`, so semantics differ from native compiled languages and may surprise generic callers. Many probes shell out to `erl -eval` and parse textual output, which ties correctness to OTP command behavior and path formatting conventions like `name-version` library directories.

## Test/Build Signals
Signals include successful discovery or required failure of `erl`/`erlc`, cached library directory/version variables from `AC_ERLANG_CHECK_LIB`, substituted install-path variables, and generated wrapper executables or `.beam` outputs from the language-driver commands.
