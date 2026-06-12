# Chunk Research: chunk_872c7f2ca86b_0002

Source path: `sources/gcc/libtool.m4`  
Line range: 7302-7561

## Scope

This chunk closes a preceding `m4_ifndef`, preserves the old `LT_AC_PROG_SED` name as an Autoconf alias for `AC_PROG_SED`, and defines two libtool-internal M4 macros:

- `_LT_CHECK_SHELL_FEATURES`: probes the configure-time shell for XSI parameter expansion, arithmetic expansion, `${#var}` length support, `+=` assignment support, `unset`, and ASCII-versus-EBCDIC `tr` behavior.
- `_LT_PROG_XSI_SHELLFNS`: emits shell helper functions into the generated libtool config file, choosing either fast XSI implementations or portable Bourne/`sed`/`expr` fallbacks based on the probe results.

The chunk is M4/autoconf generator code. Most visible shell functions are not executed while reading `libtool.m4`; they are written to `$cfgfile` through here-documents and executed later by generated libtool scripts.

## APIs And Generated Interfaces

Visible M4/autoconf surface:

- `AU_ALIAS([LT_AC_PROG_SED], [AC_PROG_SED])`: keeps the obsolete macro name available for older `configure.ac` inputs.
- `_LT_CHECK_SHELL_FEATURES`: records shell capability variables for later libtool generation.
- `_LT_PROG_XSI_SHELLFNS`: writes function definitions into `$cfgfile`.

Generated shell helper API in the XSI branch:

- `func_dirname file append nondir_replacement`: sets `func_dirname_result` using `${1%/*}` or the fallback replacement.
- `func_basename file`: sets `func_basename_result` using `${1##*/}`.
- `func_dirname_and_basename file append nondir_replacement`: sets both dirname and basename results without delegating.
- `func_stripname prefix suffix name`: removes literal prefix and suffix using shell parameter expansion, with a temporary assignment for old `pdksh`.
- `func_opt_split option`: splits `--name=value`-style input into `func_opt_split_opt` and `func_opt_split_arg`.
- `func_lo2o object`: maps `*.lo` to `*.${objext}` and leaves other names unchanged.
- `func_xform libobj-or-source`: rewrites the last suffix to `.lo`.
- `func_arith arithmetic-term...`: stores arithmetic expansion output in `func_arith_result`.
- `func_len string`: stores shell string length in `func_len_result`.

Generated shell helper API in the Bourne-compatible branch:

- `func_dirname`, `func_basename`, `func_stripname`, `func_opt_split`, `func_lo2o`, `func_xform`, `func_arith`, and `func_len` provide the same result-variable contract using `$ECHO`, `$SED`, precomputed sed scripts such as `$dirname`, `$basename`, `$lo2o`, and `expr`.
- `func_dirname_and_basename` is intentionally not emitted in this branch because `general.m4sh` already supplies a portable implementation.

Generated append helper:

- `func_append var value`: emitted after the XSI/Bourne branch. It uses shell `+=` when `lt_shell_append=yes`, otherwise it falls back to `eval "$var=$old$value"`.

## Control Flow

`_LT_CHECK_SHELL_FEATURES` runs configure-time probes in sequence:

1. Initializes `xsi_shell=no`.
2. Runs a subshell that checks XSI-style `${var##*/}`, `${var%/*}`, `${var%"$var"}`, arithmetic expansion `$(( 1 + 1 ))`, and `${#var}`. If all tests pass, it sets `xsi_shell=yes`.
3. Reports and records `xsi_shell` through `AC_MSG_RESULT` and `_LT_CONFIG_LIBTOOL_INIT`.
4. Initializes `lt_shell_append=no`.
5. Runs a subshell that tries `eval "$[1]+=\$[2]"` after `set foo baz`; if `foo` becomes `barbaz`, it sets `lt_shell_append=yes`.
6. Reports and records `lt_shell_append`.
7. Tests whether `(MAIL=60; unset MAIL)` succeeds; chooses `lt_unset=unset` or `lt_unset=false`, then declares it with `_LT_DECL`.
8. Detects ASCII versus EBCDIC by translating `X` to octal `101`; selects `lt_SP2NL` and `lt_NL2SP` commands accordingly.
9. Declares the selected space/newline conversion commands with `_LT_DECL`.

`_LT_PROG_XSI_SHELLFNS` performs generation-time branching:

1. Switches on `$xsi_shell`.
2. For `yes`, appends a here-document containing shell-parameter-expansion implementations to `$cfgfile`.
3. For all other values, appends Bourne-compatible helper functions using `$ECHO`, `$SED`, `expr`, and existing sed expressions.
4. Switches on `$lt_shell_append`.
5. Emits the `func_append` implementation that matches the earlier append-assignment probe.

## State

Configure-time state introduced or updated:

- `xsi_shell`: `yes` when the shell supports the tested XSI constructs; otherwise `no`.
- `lt_shell_append`: `yes` when the shell supports `var+=value` assignment through `eval`; otherwise `no`.
- `lt_unset`: either `unset` or `false`, abstracting whether `unset` is safe to use.
- `lt_SP2NL` and `lt_NL2SP`: platform-specific `tr` command strings for converting spaces to newlines and newlines to spaces.

Generated-script state contract:

- Each generated helper writes to a named global result variable such as `func_dirname_result`, `func_basename_result`, `func_stripname_result`, `func_opt_split_opt`, `func_opt_split_arg`, `func_lo2o_result`, `func_xform_result`, `func_arith_result`, or `func_len_result`.
- The functions avoid returning values on stdout except through these result variables, which is important because generated libtool code composes them in shell-heavy paths.
- The here-documents append to `$cfgfile`, so correctness depends on `$cfgfile` already being initialized and writable by earlier libtool generation code.

## Dependencies

M4/autoconf dependencies visible in this chunk:

- `m4_defun`, `AU_ALIAS`, `dnl`, and M4 quoting conventions.
- `AC_MSG_CHECKING` and `AC_MSG_RESULT` for configure output.
- `_LT_CONFIG_LIBTOOL_INIT` for carrying discovered shell settings into the generated libtool configuration.
- `_LT_DECL` for declaring substituted libtool variables.

Shell/generator dependencies:

- `$cfgfile`: destination file for emitted shell functions.
- `$ECHO` and `$SED`: portable echo and sed commands configured elsewhere.
- `$dirname`, `$basename`, and `$lo2o`: sed scripts defined outside this range and consumed by Bourne fallbacks.
- `$objext`: object-file suffix used by `func_lo2o`.
- `$max_cmd_len`: fallback value used by the Bourne `func_len` implementation when `expr` fails.
- `expr`, `tr`, `unset`, `eval`, shell `case`, here-documents, parameter expansion, and arithmetic expansion.
- `general.m4sh`: provides the portable `func_dirname_and_basename` referenced but not emitted in the Bourne branch.

## Risks

- The XSI probe is a gate for many generated functions. A false positive would emit `${var##*/}`, `${#var}`, or arithmetic expansion into a shell that cannot run them; a false negative would keep libtool correct but slower.
- The `+=` probe and `func_append` implementation use `eval` with positional parameters. Callers must pass a trusted variable name as the first argument; arbitrary names or shell metacharacters would be unsafe.
- The helper functions communicate through global result variables. Nested or concurrent use in generated shell code can overwrite results if callers do not consume them immediately.
- `func_stripname` documents strict prefix/suffix limitations: no globbing or regex special characters, hashes, or percent signs. Violating those assumptions has different failure modes in the XSI and sed branches.
- Bourne fallbacks depend on sed scripts and shell variables defined outside this chunk. Incorrect `$dirname`, `$basename`, `$lo2o`, `$ECHO`, or `$SED` values would break generated helpers even though this chunk's branching is correct.
- `func_len` in the Bourne branch falls back to `$max_cmd_len` if `expr` fails. That avoids hard failure but can silently overestimate a string length.
- ASCII/EBCDIC detection and `tr` command selection are fragile by design because older platform `tr` implementations handle escapes differently; the Solaris 8 `/usr/ucb/tr` note explains one such portability constraint.
- `func_xform` rewrites the last suffix to `.lo`. Inputs with no dot or unusual names rely on sed/parameter-expansion behavior that may not match higher-level expectations unless callers normalize inputs.

## Unresolved Cross-Chunk References

- Line 7302 closes an earlier `m4_ifndef`; the opening macro guard and the definition it protects are outside this requested range.
- `_LT_CONFIG_LIBTOOL_INIT` and `_LT_DECL` are called here but defined elsewhere in `libtool.m4`.
- `$cfgfile` setup and the broader sequence that calls `_LT_PROG_XSI_SHELLFNS` are outside this chunk.
- The sed expressions stored in `$dirname`, `$basename`, and `$lo2o`, plus `$ECHO`, `$SED`, `$objext`, and `$max_cmd_len`, are initialized in other chunks.
- The portable `func_dirname_and_basename` for non-XSI shells comes from `general.m4sh`, not from this chunk.
- Later generated libtool code that calls `func_dirname`, `func_basename`, `func_append`, and the other emitted helpers is outside this line range and is needed to fully assess caller-side assumptions.
