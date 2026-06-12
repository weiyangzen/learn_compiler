# Research: sources/automake/m4/cond.m4

## Purpose
`cond.m4` implements `AM_CONDITIONAL`, the core Automake macro for defining boolean conditions that generated makefiles turn into `FOO_TRUE` and `FOO_FALSE` substitutions.

## Important APIs/Data Structures
- Public macro: `AM_CONDITIONAL(NAME, SHELL-CONDITION)`.
- Substituted variables: `NAME_TRUE` and `NAME_FALSE`.
- Internal trace/state marker: `_AM_COND_VALUE_NAME`.
- Uses `_AM_SUBST_NOTMAKE` to suppress normal make-variable output for the generated condition flags.

## Control Flow
- The macro rejects reserved condition names `TRUE` and `FALSE`.
- It registers the true/false substitution variables, records the original shell condition in an M4 definition, and emits shell code that sets either `NAME_TRUE` or `NAME_FALSE` to `#`.
- An `AC_CONFIG_COMMANDS_PRE` guard fails configure generation if the condition variables were never defined, catching conditional expansion misuse.

## Dependencies
- Depends on `m4/substnot.m4` for `_AM_SUBST_NOTMAKE`.
- Interacts with `m4/cond-if.m4`, which consumes the saved `_AM_COND_VALUE_*` metadata.
- Uses core Autoconf macros such as `AC_SUBST` and `AC_CONFIG_COMMANDS_PRE`.

## Integration Points
- Central to Automake's conditional sections in `Makefile.am`.
- The emitted `*_TRUE`/`*_FALSE` substitutions are consumed by generated `Makefile.in` templates.
- Also supports conditional config-output generation through `AM_COND_IF`.

## Risks
- If users expand `AM_CONDITIONAL` only conditionally, the pre-config hook intentionally errors, because generated makefiles need stable substitutions.
- The `#` convention is part of longstanding Automake behavior; changing it would affect every conditional rule template.
- Name collisions or reserved-name misuse are surfaced early but can still break legacy configure scripts.

## Test/Build Signals
- Generated makefiles should contain properly functioning conditional rule blocks.
- Configure-time errors catch undefined or invalid condition declarations.
- Any project using `AM_CONDITIONAL` indirectly exercises this file during autoreconf/configure generation.
