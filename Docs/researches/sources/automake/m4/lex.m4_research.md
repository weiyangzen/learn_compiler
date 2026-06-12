# Research: sources/automake/m4/lex.m4

## Purpose
`lex.m4` wraps `AC_PROG_LEX` so Automake gets a better fallback when no lexer generator is installed, replacing `LEX=:` with a `missing`-based diagnostic command.

## Important APIs/Data Structures
- Public macro: `AM_PROG_LEX([OPTIONS])`.
- It requires `AM_MISSING_HAS_RUN` to populate `am_missing_run`.
- The key variable is `LEX`.

## Control Flow
- The macro requires a sufficiently modern `missing` wrapper.
- It either respects a prior `AC_PROG_LEX` expansion or invokes `AC_PROG_LEX($@)` itself.
- If `LEX` ends up as `:`, it rewrites it to `${am_missing_run}flex`, so later build steps fail with actionable messaging instead of a silent shell no-op.

## Dependencies
- Depends on Autoconf's `AC_PROG_LEX` and Automake's `m4/missing.m4`.
- Runtime fallback depends on the distributed `missing` script and on `flex` as the recommended missing tool.
- Used at configure-generation time.

## Integration Points
- Supports lexer-related generated rules, often alongside `sources/automake/lib/ylwrap`.
- The `missing` integration improves user diagnostics for maintainer-only regeneration steps.
- Installed as part of Automake's standard macro set via `m4/local.mk`.

## Risks
- The macro deliberately changes Autoconf's default failure behavior, so callers relying on `LEX=:` semantics would behave differently.
- Because it picks `flex` as the fallback tool name, projects expecting a different `lex` implementation may still need overrides.
- Macro-ordering details matter; the comment warns about `dnl` placement affecting output.

## Test/Build Signals
- Configure output should set `LEX` either to a real lexer or a `missing` wrapper command.
- Regeneration of `.l` sources without a lexer installed should produce helpful warnings rather than obscure failures.
- Successful interplay with lexer build rules is the downstream integration signal.
