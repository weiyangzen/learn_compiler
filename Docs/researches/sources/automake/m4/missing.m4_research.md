# Research: sources/automake/m4/missing.m4

## Purpose
`missing.m4` wires Automake's `missing` helper into configure-time tool variables so maintainer-only programs can degrade to advisory wrappers when absent.

## Important APIs/Data Structures
- Macros: `AM_MISSING_PROG(NAME, PROGRAM)` and `AM_MISSING_HAS_RUN`.
- Variables: `MISSING` and `am_missing_run`.
- The helper script contract includes the `--is-lightweight` probe.

## Control Flow
- `AM_MISSING_HAS_RUN` requires auxiliary-directory expansion and the `missing` helper file, defaults `MISSING` if unset, and executes `eval "$MISSING --is-lightweight"`.
- If the helper is modern enough it sets `am_missing_run="$MISSING "`; otherwise it clears the prefix and emits a warning.
- `AM_MISSING_PROG` uses that prefix to define tool variables such as `ACLOCAL` or `AUTOMAKE`, then substitutes them into configure output.

## Dependencies
- Depends on `m4/auxdir.m4` and the distributed `sources/automake/lib/missing` script.
- Uses `AC_REQUIRE_AUX_FILE`, `AC_SUBST`, and standard shell evaluation.
- Consumed widely by `m4/init.m4` and by `m4/lex.m4`.

## Integration Points
- `AM_INIT_AUTOMAKE` uses it to define `ACLOCAL`, `AUTOCONF`, `AUTOMAKE`, `AUTOHEADER`, and `MAKEINFO`.
- `AM_PROG_LEX` uses the resulting `am_missing_run` prefix for lexer fallback behavior.
- Downstream builds see friendlier diagnostics when maintainer tools are absent.

## Risks
- The macro must preserve compatibility with old `missing` scripts while still detecting modern features.
- `eval` is necessary for `$SHELL` expansion but always raises quoting sensitivity.
- If `MISSING` is overridden incorrectly by the user, many maintainer-tool variables degrade together.

## Test/Build Signals
- Configure warnings clearly indicate when the `missing` script is too old or absent.
- Tool variables substituted through `AM_MISSING_PROG` should include the wrapper prefix when appropriate.
- Successful maintainer-rule failures should print advisory output rather than raw `command not found` errors.
