# Research: sources/gcc/gcc/dce.h

## Purpose
`dce.h` is the minimal public header for GCC's RTL dead-code elimination implementation. It exports the callable entry points used by other RTL passes or DF infrastructure.

## Important APIs/data structures
- `run_word_dce()`: byte/word-granularity fast DCE helper.
- `run_fast_dce()`: standard fast RTL DCE driver.
- `run_fast_df_dce()`: special fast DCE mode used while DF is already in progress.

## Control flow
The header itself has no executable logic. Its role is to expose the three runtime entry points implemented in `dce.cc`, letting other parts of the RTL backend invoke DCE directly without constructing pass objects.

## Dependencies
- Depends entirely on implementations in `dce.cc`.
- Included by code that needs to trigger DCE imperatively rather than through pass registration.

## Integration points
- `run_fast_df_dce` is specifically designed for DF live-range machinery.
- `run_fast_dce` and `run_word_dce` allow other backend flows to invoke the DCE algorithm outside the normal pass-manager path.

## Risks
- Because the header exposes only entry points and not preconditions, callers must already know whether DF is initialized and which mode is safe.
- The small API surface hides substantial side effects on DF state, CFG state, and debug info.

## Test/build signals
- Build correctness is limited to declaration/definition consistency.
- Runtime behavior is covered through the `dce.cc` pass implementations and their regression coverage.
