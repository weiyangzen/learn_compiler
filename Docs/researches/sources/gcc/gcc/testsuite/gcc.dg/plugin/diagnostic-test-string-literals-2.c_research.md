# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-string-literals-2.c

## Purpose
- Exercises substring location recovery inside string literals via the synthetic `__emit_string_literal_range` helper.
- Stresses stringified macros and concatenations that are expected to fail location recovery or trigger `cpp_interpret_string_1` failures.

## Important APIs/Data Structures
- The key API is `__emit_string_literal_range (const void *literal, int caret_idx, int start_idx, int end_idx)`.
- The files combine ordinary strings, concatenated tokens, macros, UCNs, raw strings, and tracking-mode flags so the plugin sees both supported and unsupported inputs.

## Control Flow
- Compilation reaches each helper call, the plugin tries to recover a `location_t` for the requested substring, and then emits either a `range` warning or an explanatory error.
- DejaGnu matches both success cases and failure wording such as character-set mismatches, multi-line raw-string failures, or disabled macro tracking.

## Dependencies
- Depends on `diagnostic_plugin_test_string_literals.cc`, which uses `substring_loc` and requires integer-constant indices.
- The negative tracking-mode files also depend on GCC honoring the explicit `-ftrack-macro-expansion` setting.

## Integration Points
- Direct consumer of `diagnostic_plugin_test_string_literals.cc`.
- The negative variants deliberately validate plugin error text, not just successful range extraction.

## Risks
- Substring recovery is delicate around escaped text, raw strings, and macro expansion, so wording-sensitive failures are common regression points.
- The exact error strings are part of the test contract.

## Test/Build Signals
- The broad positive file uses `-O -fdiagnostics-show-caret`; the negative files use explicit macro-tracking flags.
- Success is encoded inline through `dg-warning`, `dg-error`, and multiline output blocks.
