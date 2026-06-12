# Research: sources/gcc/fixincludes/fixtests.c

## Purpose
`fixtests.c` implements custom fix applicability predicates that cannot be expressed as pure regex, checksum, or shell `test` expressions. It is the dispatch layer behind `TT_FUNCTION` tests in generated fix descriptors.

## Important APIs/Data Structures
- `t_test_proc`: function signature for custom predicates returning `APPLY_FIX` or `SKIP_FIX`.
- `test_entry_t`: maps a textual test name to a function pointer.
- `machine_name_test`: scans preprocessor conditionals for forbidden machine-name identifiers.
- `stdc_0_in_system_headers_test`: special-case predicate tied to `STDC_0_IN_SYSTEM_HEADERS`.
- `run_test(t_name, f_name, text)`: exported dispatcher used by `fixincl.c`.

## Control Flow
1. `run_test` builds a static dispatch table from `FIX_TEST_TABLE`.
2. It linearly searches for the named predicate.
3. Matching entries invoke the selected function on filename and file text.
4. Unknown names report an internal `fixincludes` error and terminate.

Detailed predicate flow:
- `machine_name_test` lazily obtains compiled regexes from `mn_get_regexps`, iterates each `#if/#ifdef/#ifndef` line, and applies the forbidden-name regex inside the conditional span.
- `stdc_0_in_system_headers_test` is effectively a compile-time/target-mode toggle.

## Dependencies
- Includes `fixlib.h`.
- Uses `mn_get_regexps`, `xregexec`, `strchr`, `strcmp`, and shared environment globals.
- Relies on `ENV_TABLE` declarations for external environment-backed globals.

## Integration Points
- `inclhack.def` names function tests without the `_test` suffix; generated fix descriptors pass those names into `run_test`.
- `fixincl.c::fix_applies` invokes `run_test` for `TT_FUNCTION` entries.
- The `machine_name` logic depends on `MN_NAME_PAT` supplied through the environment and compiled in `fixlib.c`.

## Risks
- Dispatch is string-based; generated test names and function table names must stay synchronized.
- The developer note explicitly forbids stdout output because the main pipeline may close or repurpose it.
- `machine_name_test` intentionally ignores comment stripping on `#if` lines, trading precision for simplicity.

## Test/Build Signals
- Build signal is successful linkage of `run_test` with generated descriptors referencing function tests.
- Runtime signal for drift is `fixincludes error: the '<name>' fix test is unknown`.
- `tests/base/...` fixture generation indirectly exercises these predicates when specific fixes are selected or suppressed.
