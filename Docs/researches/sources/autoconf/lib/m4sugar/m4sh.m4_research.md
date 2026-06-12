# Research: sources/autoconf/lib/m4sugar/m4sh.m4

## Purpose
This file is M4sh’s core standard library: an M4 layer that generates portable shell code for configure scripts and related tools. It defines diversion layout, shell sanitization, better-shell detection, message/error helpers, quoting utilities, path and filesystem helpers, version comparison, identifier/literal analysis, variable operations, and the top-level `AS_INIT`/`AS_PREPARE` bootstrap sequence used by Autoconf and Autotest.

## Important APIs/data structures
- Diversion map via `_m4_divert(...)`: `BINSH`, `HEADER-REVISION`, `HEADER-COMMENT`, `HEADER-COPYRIGHT`, `M4SH-SANITIZE`, `M4SH-INIT-FN`, `M4SH-INIT`, and `BODY`. This is the assembly backbone for generated shell scripts.
- Bootstrap and shell-selection APIs:
  - `AS_INIT`, `AS_PREPARE`, `_AS_PREPARE`
  - `AS_BOURNE_COMPATIBLE`, `_AS_BOURNE_COMPATIBLE`
  - `_AS_DETECT_REQUIRED`, `_AS_DETECT_SUGGESTED`, `_AS_DETECT_BETTER_SHELL`, `_AS_REEXEC_WITH_SHELL`
  - `_AS_ENSURE_STANDARD_FDS`
- Macro dependency and function-emission APIs:
  - `AS_REQUIRE`
  - `AS_REQUIRE_SHELL_FN`, `_AS_REQUIRE_SHELL_FN`
- Control/message helpers:
  - `AS_CASE`, `AS_IF`, `AS_EXIT`, `AS_SET_STATUS`, `AS_UNSET`
  - `AS_MESSAGE`, `AS_WARN`, `AS_ERROR`
  - `AS_LINENO_PUSH`, `AS_LINENO_POP`, `AS_ME_PREPARE`
- String and literal analysis:
  - `AS_ESCAPE`, `_AS_ESCAPE`
  - `AS_IDENTIFIER_IF`
  - `AS_LITERAL_IF`, `AS_LITERAL_WORD_IF`, `AS_LITERAL_HEREDOC_IF`
  - `AS_TR_SH`, `AS_TR_CPP`
- Filesystem/runtime helpers:
  - `AS_MKDIR_P`, `_AS_MKDIR_P`
  - `AS_SET_CATFILE`
  - `AS_TMPDIR`
  - `AS_UNAME`
  - `AS_VERSION_COMPARE`
- Variable-polymorphism APIs:
  - `AS_VAR_APPEND`, `AS_VAR_ARITH`, `AS_VAR_COPY`, `AS_VAR_GET`, `AS_VAR_IF`, `AS_VAR_PUSHDEF`, `AS_VAR_SET`, `AS_VAR_SET_IF`, `AS_VAR_TEST_SET`
- Compatibility/back-compat shims:
  - `as_echo`, `as_echo_n`
  - `AS_SHELL_SANITIZE`
  - copied diversion alias `_m4_divert(NOTICE)` for Libtool expectations.

## Control flow
The file’s control flow is layered. First it establishes diversion numbering so later macros can emit shell fragments into the correct phase of the final script. `AS_PREPARE` and `AS_INIT` are the top-level generation entry points: they emit shell-sanitization code, required helper functions, initialization code, forbidden-token rules, and the script header.

Shell portability is handled early. `AS_BOURNE_COMPATIBLE` and `_AS_BOURNE_COMPATIBLE` normalize shell behavior. `_AS_DETECT_REQUIRED` and `_AS_DETECT_SUGGESTED` accumulate feature probes into M4 sets, and `_AS_DETECT_BETTER_SHELL` expands into a shell program that tests the current shell, scans candidate shells in `/bin`, `/usr/bin`, and `$PATH`, optionally re-execs under `CONFIG_SHELL`, or aborts with diagnostics. `_AS_REEXEC_WITH_SHELL` performs the actual `exec` while preserving `-v`/`-x`.

From there the library provides composable code-generation helpers. `AS_REQUIRE` and `AS_REQUIRE_SHELL_FN` ensure shared initialization or shell function definitions are emitted once into initialization diversions. User-facing shell constructs such as `AS_CASE`, `AS_IF`, and message APIs expand to portable shell fragments. Literal analysis macros choose faster M4-only paths when expressions are static, falling back to shell-safe transformations when they are not. Variable helpers similarly select optimized implementations based on shell capabilities discovered during preparation.

The file ends by tying these pieces into a uniform API for higher-level clients. Autoconf macros and Autotest macros call into M4sh for quoting, message logging, path handling, temp directories, variable operations, and shell bootstrap rather than generating raw shell ad hoc.

## Dependencies
- Requires GNU M4 and M4sugar facilities throughout: sets, quoting, diversion control, regex matching, transliteration, `m4_defun`, `m4_define`, and `m4_require`-style orchestration.
- Generates shell code that depends only on broadly portable POSIX/Bourne features when possible, but contains explicit workarounds for shells like `zsh`, `pdksh`, Solaris `sh`, QNX `expr`, and others.
- Serves as a direct dependency of Autoconf and Autotest macro libraries, including `sources/autoconf/lib/autotest/general.m4`.

## Integration points
- `sources/autoconf/lib/autotest/general.m4` builds directly on this file’s diversion scheme and shell APIs such as `AS_INIT`, `AS_PREPARE`, `AS_IF`, `AS_CASE`, `AS_ESCAPE`, and `AS_ECHO`.
- `sources/autoconf/lib/freeze.mk` and `sources/autoconf/lib/local.mk` package this file as part of `dist_m4sugarlib_DATA` and rebuild `lib/m4sugar/m4sh.m4f` when it changes.
- Libtool and third-party macros rely on some undocumented internals, reflected by compatibility glue like `_m4_divert(NOTICE)` and obsolete `as_echo` variables.
- The generated shell APIs are foundational for configure scripts, testsuites, and child scripts produced via `AS_INIT_GENERATED`.

## Risks
- This file encodes a large body of shell-portability knowledge. Regressions can surface only on niche or old shells, making changes hard to validate exhaustively.
- Diversion ordering is critical. Moving initialization between `M4SH-SANITIZE`, `M4SH-INIT-FN`, `M4SH-INIT`, and `BODY` can break scripts in ways that are hard to trace back to expansion time.
- Many macros optimize between literal and indirect cases for speed. Incorrect literal classification can produce malformed quoting or security-sensitive shell expansion bugs.
- Backward-compatibility hooks for external consumers constrain refactoring; undocumented internals may still be used in the wild.

## Test/build signals
- `sources/autoconf/lib/local.mk` distributes this file, includes it in `TAGS_FILES`, and scans it with forbidden-pattern checks.
- `sources/autoconf/lib/freeze.mk` declares `lib/m4sugar/m4sh.m4f: $(m4sh_m4f_dependencies)`, so successful freeze rebuilds are a key build signal.
- Downstream validation is broad: any generated configure script or Autotest suite that depends on M4sh exercises this file’s bootstrap, quoting, messaging, and portability logic.
