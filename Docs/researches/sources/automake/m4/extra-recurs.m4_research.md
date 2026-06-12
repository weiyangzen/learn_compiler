# Research: sources/automake/m4/extra-recurs.m4

## Purpose
`extra-recurs.m4` defines a trace-only macro that lets Automake learn about user-defined recursive targets so it can propagate matching recursive rules into generated makefiles.

## Important APIs/Data Structures
- Public macro: `AM_EXTRA_RECURSIVE_TARGETS`.
- The macro body is intentionally empty; its meaning exists through Automake tracing rather than shell execution.

## Control Flow
- There is no runtime control flow. Expanding the macro simply leaves a trace for Automake.

## Dependencies
- Depends on Automake's macro-tracing machinery.
- Has no shell commands or external tool usage.
- Packaged as part of the distributed Automake M4 set.

## Integration Points
- Projects use it in `configure.ac` to declare recursive targets that Automake should propagate.
- Generated makefiles elsewhere in Automake consume the trace result to emit recursive rule stubs.
- `m4/local.mk` includes it in the installed macro inventory.

## Risks
- Because the macro body is empty, accidental removal can seem harmless while silently breaking generated recursive target support.
- The comment notes argument validation is absent, so nonliteral or malformed use may not fail early.
- Any change must stay aligned with Automake's trace expectations.

## Test/Build Signals
- The signal is indirect: generated makefiles should contain recursive rules for the declared extra targets.
- There are no configure-time messages or runtime outputs from the macro itself.
- Breakage would surface as missing recursive target propagation rather than direct macro failure.
