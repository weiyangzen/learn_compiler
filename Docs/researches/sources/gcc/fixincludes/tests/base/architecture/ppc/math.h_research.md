# Research: sources/gcc/fixincludes/tests/base/architecture/ppc/math.h

## Purpose
This fixture aggregates expected-output snippets for Darwin `architecture/ppc/math.h` fixes. In this subset it records the post-fix shape for `broken_nan` and `darwin_ll_funcs_avail`-style checks.

## Important APIs/Data Structures
- Guard macros under test:
  `BROKEN_NAN_CHECK`
  `DARWIN_LL_FUNCS_AVAIL_CHECK`
- The file is mostly a placeholder fixture demonstrating that targeted problematic preprocessor lines were normalized.

## Control Flow
1. Each check macro gates its own small transformed fragment.
2. `BROKEN_NAN_CHECK` leaves a normalized `#if 1` form.
3. `DARWIN_LL_FUNCS_AVAIL_CHECK` leaves a `#if !(__DARWIN_NO_LONG_LONG)` form.

## Dependencies
- Derived from Darwin-related rules in `inclhack.def`, including `darwin_ll_funcs_avail`.
- Targets Apple architecture-specific math headers used by older SDKs.

## Integration Points
- Functions as regression output for architecture-specific Darwin header fixes.
- Related to broader Darwin math/header fixes also declared in `inclhack.def`, such as long-double availability handling.

## Risks
- The fixture is intentionally sparse, so understanding it requires knowledge of the originating rules.
- Architecture-specific paths are easy to neglect on non-Darwin hosts, making stale expectations plausible.

## Test/Build Signals
- `BROKEN_NAN_CHECK` and `DARWIN_LL_FUNCS_AVAIL_CHECK` are the direct signals.
- The normalized preprocessor lines are the expected transformed output.
- Generated preamble confirms fixture status.
