# Research: sources/distcc/src/safeguard.c

## Purpose
Implements an environment-variable safeguard against recursive distcc self-invocation, especially in masquerade setups where the wrapper might accidentally dispatch back into itself.

## Important APIs/data structures
- `dcc_recursion_safeguard()` reads `_DISTCC_SAFEGUARD` and caches the parsed numeric level.
- `dcc_increment_safeguard()` updates the environment so child invocations see a higher recursion guard level.
- Static globals `dcc_safeguard_name`, `dcc_safeguard_set`, and `dcc_safeguard_level` hold the process-local guard state.

## Control flow
On startup callers can query the current safeguard level. When spawning further compiler commands, they call `dcc_increment_safeguard()`, which mutates the last character of the static `"_DISTCC_SAFEGUARD=1"` template when a level is already present and then installs it with `putenv(strdup(...))`.

## Dependencies
Uses standard environment handling plus distcc tracing/logging for diagnostics.

## Integration points
This is part of the client-side execution safety path and is relevant anywhere distcc may launch a compiler or another distcc-wrapper-like executable.

## Risks
The increment logic is crude: it only overwrites a single digit in the static string, so multi-digit levels are not represented correctly. `putenv(strdup(...))` intentionally leaks the allocated string because environment entries must remain live. Invalid existing values collapse to level 1.

## Test/build signals
Practical validation is observing that nested distcc invocations set and honor `_DISTCC_SAFEGUARD`. Trace logs show the parsed level and the exported environment string.
