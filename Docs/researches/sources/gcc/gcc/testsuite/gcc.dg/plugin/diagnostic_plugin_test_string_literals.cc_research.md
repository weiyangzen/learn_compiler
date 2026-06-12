# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_test_string_literals.cc

## Purpose
- Implements substring location recovery for string literals and exposes it through the synthetic `__emit_string_literal_range` helper.
- It is a producer-side regression tool for diagnostics that need to point inside string tokens.

## Important APIs/Data Structures
- Important APIs are `check_for_named_call`, `substring_loc`, `emit_warning`, and `fold` on integer-constant arguments.
- The first argument must lower to `ADDR_EXPR` around `STRING_CST`; the remaining three arguments must fold to integer constants.

## Control Flow
- `plugin_init` registers a GIMPLE pass after `ssa` and sets `max_width` to 80.
- At each trigger call, `test_string_literals` decodes the literal and indices, asks `substring_loc` for a `location_t`, and emits either a `range` warning or an explanatory error.

## Dependencies
- Depends on GIMPLE scanning, `substring-locations.h`, `cpplib.h`, and the diagnostics API.
- Its behavior also depends on preprocessor tracking settings such as `track_macro_expansion`.

## Integration Points
- Direct producer for `diagnostic-test-string-literals-1.c` through `diagnostic-test-string-literals-4.c`.
- The negative harnesses explicitly validate the error strings emitted here.

## Risks
- Substring recovery around escapes, raw strings, and macros is delicate, so the plugin is intentionally strict.
- Improved failure wording would still require synchronized test updates.

## Test/Build Signals
- Contains `/* { dg-options "-O" } */`, version checking, and deterministic width selection.
- Success is visible as either `range` warnings with correct carets or explicit error text explaining why substring mapping failed.
