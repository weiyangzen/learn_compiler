# Research: sources/gcc/gcc/analyzer/function-set.cc

## Purpose
Implements a compact sorted-name set used to recognize special functions by identifier, with optional selftests validating lookup behavior.

## Important APIs/Data Structures
- `function_set::contains_name_p`: binary search over `m_names`.
- `function_set::contains_decl_p`: extracts `DECL_NAME` from a decl after `maybe_special_function_p` filtering.
- `assert_sorted` and `assert_sane`: checking-mode invariants.
- Selftests: `test_empty`, `test_odd`, `test_even`, `test_stdio_example`, exported through `analyzer_function_set_cc_tests`.

## Control Flow
- `contains_name_p` performs a standard binary search from `min`/`max` to midpoint.
- `contains_decl_p` returns early for non-special decls before checking the identifier string.
- Under `CHECKING_P`, assertions and selftests validate ordering and lookup assumptions.

## Dependencies
- Core GCC headers: `config.h`, `system.h`, `coretypes.h`, `tree.h`.
- Analyzer header `function-set.h`.
- `selftest.h` for unit-style checks.

## Integration Points
- Intended as a reusable lookup helper for other analyzer modules that maintain fixed sorted function-name tables.
- Selftest entry point plugs into GCC's analyzer selftest suite.

## Risks
- Constructor trusts callers to provide sorted, unique names; incorrect ordering silently breaks release builds.
- `contains_decl_p` only considers decls recognized by `maybe_special_function_p`, so callers must understand that filter.

## Test/Build Signals
- Strongest explicit test signal in this work item: built-in selftests behind `CHECKING_P`.
- Compiled only when `ENABLE_ANALYZER` is enabled.
