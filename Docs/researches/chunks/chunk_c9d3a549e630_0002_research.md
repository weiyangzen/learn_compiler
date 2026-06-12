# Chunk Research: chunk_c9d3a549e630_0002

Source path: `sources/newlib-cygwin/libtool.m4`
Line range: 7355-7461

## Scope

This chunk is the Bourne-compatible fallback half of `_LT_PROG_XSI_SHELLFNS`, plus the following `lt_shell_append` dispatch. The macro appends shell function definitions to the generated libtool configuration file referenced by `$cfgfile`. Lines 7355-7434 close the preceding XSI branch and emit fallback implementations that avoid XSI parameter expansion and arithmetic syntax. Lines 7436-7460 then emit one of two `func_append` implementations depending on whether the configure-time shell supports `+=`.

## APIs Emitted

- `func_dirname file append nondir_replacement`: computes a dirname into global result variable `func_dirname_result`. It pipes the input through `$SED "$dirname"`, compares the sed result with the original string, and returns the third argument when no directory component was removed; otherwise it appends the second argument to the computed directory.
- `func_basename file`: computes a basename into `func_basename_result` with `$SED "$basename"`.
- `func_stripname prefix suffix name`: strips a prefix and suffix from the third argument into `func_stripname_result`. It has a special branch for suffixes beginning with `.` so the emitted sed expression escapes the literal dot.
- `func_opt_split option`: splits an option containing `=` into `func_opt_split_opt` and `func_opt_split_arg`, using local sed scripts `my_sed_long_opt` and `my_sed_long_arg`.
- `func_lo2o object`: transforms a libtool object path into the corresponding object path via `$SED "$lo2o"`, storing the result in `func_lo2o_result`.
- `func_xform libobj-or-source`: changes the last dotted suffix of its input to `.lo`, storing `func_xform_result`.
- `func_arith arithmetic-term...`: evaluates arithmetic with `expr "$[@]"`, storing `func_arith_result`.
- `func_len string`: computes string length with `expr "$[1]" : ".*"` and falls back to `$max_cmd_len` if `expr` fails, storing `func_len_result`.
- `func_append var value`: appends the second argument to a variable named by the first argument. If `$lt_shell_append` is `yes`, it emits `eval "$[1]+=\$[2]"`; otherwise it emits the portable reassignment form `eval "$[1]=\$$[1]\$[2]"`.

All emitted helpers communicate through global `*_result` variables rather than stdout, matching libtool's generated shell helper convention.

## Control Flow

The chunk begins in the default arm of `case $xsi_shell in` from the enclosing `_LT_PROG_XSI_SHELLFNS` macro. When `xsi_shell` is not `yes`, the macro writes a heredoc to `$cfgfile` containing fallback helper definitions. The heredoc ends at line 7433, and line 7434 closes the `xsi_shell` case.

Afterward, a separate `case $lt_shell_append in` chooses the emitted body for `func_append`. The two arms produce the same public helper name but different implementation text. The final `])` at line 7461 closes the m4 definition.

## State and Data Dependencies

- Runtime state written by the generated shell code includes `func_dirname_result`, `func_basename_result`, `func_stripname_result`, `func_opt_split_opt`, `func_opt_split_arg`, `func_lo2o_result`, `func_xform_result`, `func_arith_result`, and `func_len_result`.
- Macro-generation state depends on `$cfgfile`, `$xsi_shell`, and `$lt_shell_append`.
- The fallback implementations depend on generated shell variables or commands from other parts of `libtool.m4`: `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, `$objext`, and `$max_cmd_len`.
- `lt_shell_append` is determined earlier by `_LT_CHECK_SHELL_FEATURES` and exported into the libtool configuration initialization, so this chunk assumes that probe already ran before `_LT_PROG_XSI_SHELLFNS` emits code.
- The `dnl` comments note that `func_dirname_and_basename` is not emitted here because a portable version is already supplied by `general.m4sh`.

## Dependencies

This chunk relies on Autoconf/m4 quoting semantics. The `$[1]`, `$[2]`, `$[@]`, and `$[*]` forms are m4-quoted shell positional parameters that should be emitted as ordinary shell `$1`, `$2`, `$@`, and `$*` in the generated script. The sed expressions also rely on libtool-provided sed fragments for dirname, basename, and `.lo` to object conversion.

The generated shell code requires standard Bourne shell constructs, command substitution, `case`, `test`, `eval`, `expr`, `sed`, and `echo` behavior mediated by `$ECHO`. It deliberately avoids XSI-only `${var%pattern}`, `${var#pattern}`, `$((...))`, and `${#var}` in this fallback path.

## Risks

- `func_append` uses `eval` with a variable name argument. Callers must pass trusted variable names; untrusted names or values with unexpected shell syntax could create command-injection behavior in generated libtool scripts.
- The fallback helpers use sed and echo pipelines for common string operations. This is slower than the XSI branch and can be sensitive to unusual filenames, embedded newlines, or echo portability edge cases.
- `func_stripname` assumes prefixes and suffixes do not contain globbing or regex special characters, hashes, or percent signs. The comments document this API contract, but misuse by callers would produce incorrect sed substitutions.
- `func_len` falls back to `$max_cmd_len` if `expr` fails. That prevents hard failure but can hide length-calculation problems and may make command-length decisions overly conservative or inaccurate.
- `func_arith` delegates directly to `expr`; malformed arithmetic terms or operators passed by callers will surface as `expr` failures or unexpected output.
- The sed scripts for long option splitting target `--option=value`-style inputs. Options without `=` will not be split in the same way as the XSI branch unless caller inputs match the expected contract.

## Unresolved Cross-Chunk References

- The opening of `_LT_PROG_XSI_SHELLFNS`, the `xsi_shell` case, and the XSI optimized implementations are above this range at lines 7259-7354.
- The feature probes that set `xsi_shell` and `lt_shell_append` are above this range in `_LT_CHECK_SHELL_FEATURES`, around lines 7214-7233.
- Definitions or declarations for `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, `$objext`, and `$max_cmd_len` are outside this chunk.
- Call sites for the emitted `func_*` helpers are expected in generated libtool script code or other m4 fragments, not in this specific line range.
- The portable `func_dirname_and_basename` mentioned in comments is provided by `general.m4sh`, outside this source chunk.
