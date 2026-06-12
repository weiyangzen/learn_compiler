# Research: sources/automake/m4/as.m4

## Purpose
`as.m4` provides Automake's assembler-tool setup macro, defaulting assembler compilation to the C compiler and optionally enabling dependency tracking for assembly sources.

## Important APIs/Data Structures
- Public macro: `AM_PROG_AS`.
- User variables: `CCAS` and `CCASFLAGS`.
- Internal dependency hook: `_AM_DEPENDENCIES([CCAS])`, gated by `_AM_IF_OPTION([no-dependencies], ...)`.

## Control Flow
- The macro requires `AC_PROG_CC`.
- It defaults `CCAS` to `$CC` and `CCASFLAGS` to `$CFLAGS` unless the user already set them.
- It exposes both variables with `AC_ARG_VAR` and, unless the `no-dependencies` option is active, wires assembler dependency tracking into configure output.

## Dependencies
- Depends on `AC_PROG_CC`, `m4/options.m4`, and `m4/depend.m4`.
- Uses no direct external tools beyond whatever compiler ultimately populates `CC`.
- Consumed at M4/configure time.

## Integration Points
- Used by projects with assembly sources in Automake-generated builds.
- Shares dependency-tracking infrastructure with C and other language macros.
- Its variables become makefile substitutions consumed by assembly compile rules.

## Risks
- Defaulting assembly compilation to the C compiler is pragmatic but not always correct on exotic toolchains.
- Dependency tracking for assembler sources inherits the complexity of compiler-mode probing from `_AM_DEPENDENCIES`.
- Mis-set `CCASFLAGS` can be hard to debug because the defaults are indirect.

## Test/Build Signals
- Configure output should expose `CCAS` and `CCASFLAGS`.
- Assembly builds succeeding without manual variable overrides are the main build signal.
- If dependency tracking is enabled, configure also exercises the `_AM_DEPENDENCIES([CCAS])` path.
