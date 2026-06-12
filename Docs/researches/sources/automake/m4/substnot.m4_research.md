# Research: sources/automake/m4/substnot.m4

## Purpose
`substnot.m4` defines trace macros that tell Automake not to emit default `VARIABLE = @VARIABLE@` assignments in `Makefile.in` for specific substituted variables.

## Important APIs/Data Structures
- Internal macro: `_AM_SUBST_NOTMAKE(VARIABLE)`.
- Public macro: `AM_SUBST_NOTMAKE(VARIABLE)`.
- The macro bodies are intentionally empty; the semantics exist through Automake tracing.

## Control Flow
- There is no shell-time control flow.
- `AM_SUBST_NOTMAKE` simply forwards to `_AM_SUBST_NOTMAKE` so user-facing code and internal macros share the same trace marker.

## Dependencies
- Depends on Automake's tracing engine.
- Used by macros such as `cond.m4`, `depend.m4`, `init.m4`, and `silent.m4`.
- Installed with the public macro set.

## Integration Points
- Prevents variables like conditional markers or helper internals from being redundantly emitted into generated makefiles.
- Helps separate configure substitutions that should exist only for template expansion from user-visible make variables.
- It is a low-level coordination primitive across the macro set.

## Risks
- The empty implementation can hide its importance; removing or renaming it would alter generated `Makefile.in` content widely.
- Consumers depend on tracing, so changes must stay aligned with Automake's parser.
- Misuse can make variables unexpectedly disappear from generated makefiles.

## Test/Build Signals
- The signal is indirect: generated `Makefile.in` files should omit default assignments for marked variables.
- Configure itself produces no messages from this file.
- Regression testing should inspect generated makefiles for variables intentionally suppressed by these markers.
