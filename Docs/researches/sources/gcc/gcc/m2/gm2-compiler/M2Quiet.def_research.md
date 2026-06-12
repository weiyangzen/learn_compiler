# Research: sources/gcc/gcc/m2/gm2-compiler/M2Quiet.def

## Purpose
`M2Quiet` provides a quiet-aware printing layer. It mirrors the small `printf` family while giving the compiler a single place to suppress non-essential output when the quiet option is active.

## Important APIs/data structures
The module exports `qprintf0` through `qprintf4`, with the same fixed-arity pattern and `ARRAY OF BYTE` argument passing style as `M2Printf`. There are no exposed state types; the behavior is controlled implicitly through compiler option state.

## Control flow
Callers format a message through the matching `qprintf*` overload and let the module decide whether to emit it. This keeps "should this be printed?" checks out of callers and centralizes the quiet policy.

## Dependencies
The definition imports `SYSTEM.BYTE`. Its practical dependency is the global quiet flag owned elsewhere, almost certainly `M2Options.Quiet`, plus the lower-level printing machinery it likely delegates to.

## Integration points
This is a convenience layer for progress messages, informational diagnostics, or reports that should disappear under `-fquiet`. It complements `M2Printf` rather than replacing it.

## Risks
Because suppression policy is hidden, callers must use the right print path for the right class of message. Routing required diagnostics through `M2Quiet` would risk losing important output.

## Test/build signals
The mirrored overload set is the main signal that this module is a policy wrapper, not a new formatter. Validation should focus on output presence/absence under quiet and non-quiet builds.
