# Research: sources/automake/m4/cond-if.m4

## Purpose
`cond-if.m4` provides an Automake-aware conditional execution macro so `AC_CONFIG_*`-style expansions can occur conditionally while still being traceable by Automake.

## Important APIs/Data Structures
- Trace-only markers: `_AM_COND_IF`, `_AM_COND_ELSE`, `_AM_COND_ENDIF`.
- Public macro: `AM_COND_IF(COND, [IF-TRUE], [IF-FALSE])`.
- It relies on condition definitions recorded as `_AM_COND_VALUE_<name>` by `AM_CONDITIONAL`.

## Control Flow
- The macro first validates that the named condition exists, otherwise raising `m4_fatal`.
- It emits trace markers around a shell `if test -z "$$1_TRUE"` branch.
- The true and false branches inline the caller-provided M4 fragments so Automake can see the conditional structure during tracing.

## Dependencies
- Depends on `m4/cond.m4` to have defined the condition metadata.
- Consumed entirely at M4/configure-generation time.
- Uses Automake tracing rather than external tools.

## Integration Points
- Supports conditional instantiation of `AC_CONFIG_FOOS` or similar macros while preserving Automake visibility.
- Works with the `*_TRUE`/`*_FALSE` substitution variables created by `AM_CONDITIONAL`.
- Important for generated makefile correctness when files or outputs are conditionally configured.

## Risks
- Misuse with an undefined condition fails at M4 expansion time, not at runtime.
- Because it mixes shell conditionals with M4 tracing markers, edits can easily break Automake's ability to see conditional outputs.
- The logic depends on the exact `NAME_TRUE` convention from `AM_CONDITIONAL`.

## Test/Build Signals
- Successful use means Automake traces conditionally generated outputs correctly.
- Failure manifests as `m4_fatal` for unknown conditions or as missing generated rules/files if tracing is broken.
- It is best validated indirectly through configure scripts that use conditional `AC_CONFIG_*` expansions.
