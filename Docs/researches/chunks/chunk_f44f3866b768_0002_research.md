# Chunk Research: chunk_f44f3866b768_0002

Source path: `sources/gcc/libgo/config/libtool.m4`
Line range: 7353-7508

## Scope

This chunk is inside the `_LT_PROG_XSI_SHELLFNS` M4 macro. The macro emits shell helper functions into the generated libtool configuration file via `cat << \_LT_EOF >> "$cfgfile"`. The slice begins in the XSI-shell branch, closes that here-document, emits the Bourne-compatible fallback branch, then emits a separate `func_append` implementation selected by `$lt_shell_append`.

## APIs and Generated Functions

- `func_stripname prefix suffix name`: strips a known prefix and suffix from `name`, writing the result to global shell variable `func_stripname_result`.
- `func_opt_split option`: splits an option of the form `--name=value`, writing `func_opt_split_opt` and `func_opt_split_arg`.
- `func_lo2o object`: converts a `.lo` libtool object name to an ordinary object name using `${objext}` or the `$lo2o` sed script, writing `func_lo2o_result`.
- `func_xform libobj-or-source`: converts an input path by replacing/removing its extension with `.lo`, writing `func_xform_result`.
- `func_arith arithmetic-term...`: evaluates shell arithmetic into `func_arith_result`.
- `func_len string`: returns string length in `func_len_result`.
- Bourne fallback only: `func_dirname file append nondir_replacement` and `func_basename file`, both using `$SED` scripts and writing `func_dirname_result` / `func_basename_result`.
- `func_append var value`: appends a value to the named shell variable. It is emitted after the XSI/Bourne helper choice, with one version for shells supporting `+=` assignment and one portable fallback using variable expansion through `eval`.

These are generated shell APIs, not M4 APIs. They communicate almost entirely through conventional global result variables rather than stdout or return codes.

## Control Flow

Lines 7353-7401 complete the `case $xsi_shell in yes)` branch that started before this chunk. This XSI branch uses shell parameter expansion for prefix/suffix stripping, option splitting, `.lo` conversion, extension replacement, arithmetic, and string length.

Lines 7402-7481 define the default `*)` branch for non-XSI or less capable Bourne-compatible shells. The fallback branch writes analogous helper functions, but implements them with `$ECHO`, `$SED`, and `expr` instead of `${parameter#pattern}`, `${#var}`, or `$((...))`. It also emits `func_dirname` and `func_basename`; `func_dirname_and_basename` is intentionally omitted because a portable version is expected from `general.m4sh`.

Lines 7483-7507 run a second, independent `case $lt_shell_append in ...)` after the XSI/Bourne helper selection. If `$lt_shell_append` is `yes`, the generated `func_append` uses `eval "$[1]+=\$[2]"`. Otherwise it emits a fallback equivalent: `eval "$[1]=\$$[1]\$[2]"`.

The chunk ends by closing the M4 macro body with `])`.

## State and Data Dependencies

- `$cfgfile` is the output file being appended with generated shell code.
- `$xsi_shell` selects the optimized XSI implementation versus the Bourne fallback implementation. Its detection occurs outside this chunk.
- `$lt_shell_append` selects whether generated shell code can rely on `var+=value`.
- `$objext` supplies the platform object extension for `.lo` to object conversion in the XSI branch.
- `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, and `$max_cmd_len` are configured outside this chunk and consumed by fallback implementations.
- Result state is held in global variables such as `func_stripname_result`, `func_opt_split_opt`, `func_opt_split_arg`, `func_lo2o_result`, `func_xform_result`, `func_arith_result`, `func_len_result`, `func_dirname_result`, and `func_basename_result`.
- M4 quoting uses `$[1]`, `$[@]`, and `$[*]` so generated shell references survive M4 expansion.

## Dependencies and Interactions

The generated functions are common libtool-script utility routines. Later generated libtool code is expected to call them by name and read their corresponding result variables. The fallback branch depends on sed scripts established elsewhere, particularly `$dirname`, `$basename`, and `$lo2o`, while the XSI branch depends on shell support for parameter expansion, arithmetic expansion, and `${#var}`.

The comment at lines 7426-7428 creates a cross-file dependency on `general.m4sh`: this chunk assumes that a portable `func_dirname_and_basename` has already been provided there for shells that take the fallback branch. The XSI branch defines its own version before this chunk.

## Risks and Edge Cases

- `func_stripname` assumes prefix and suffix values contain no globbing or regex-sensitive characters, except a leading dot in the suffix. Violating that contract can produce incorrect stripping, especially in the sed fallback.
- The fallback `func_opt_split` sed scripts appear tailored to long options containing `=`. Inputs without `=` may yield surprising `func_opt_split_arg` values.
- The XSI `func_arith` uses shell arithmetic expansion; invalid or shell-specific arithmetic expressions can fail differently from the fallback `expr` implementation.
- `func_len` fallback warns that the string may not start with a hyphen because it is passed to `expr`; on expression failure it returns `$max_cmd_len`, which is a conservative fallback rather than the true length.
- Both `func_append` variants use `eval` with a variable name supplied as an argument. Callers must pass trusted variable names, or this would become code injection in the generated shell script.
- The fallback implementations rely on `$ECHO | $SED`, so unusual filenames containing newlines or values interpreted by nonportable `echo` implementations may behave differently from the XSI branch.

## Unresolved Cross-Chunk References

- The start of `_LT_PROG_XSI_SHELLFNS`, the setup of `$xsi_shell`, and earlier XSI helper definitions are outside this chunk.
- Detection and declaration of `$lt_shell_append` occur before this range.
- Definitions of `$cfgfile`, `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, `$objext`, and `$max_cmd_len` are outside this chunk.
- Consumers of the emitted helper functions are outside this range, so exact call sites and assumptions about result variables require other chunks.
- The portable `func_dirname_and_basename` referenced from `general.m4sh` is not visible here.
