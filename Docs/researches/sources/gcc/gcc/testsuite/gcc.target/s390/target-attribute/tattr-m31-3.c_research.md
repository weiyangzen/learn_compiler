# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-3.c

## Purpose
This test verifies that the S/390 `tune=` target option can be overridden per function, switching between `z10` and `z13` tuning models while leaving the architectural baseline unchanged. It covers attribute overrides, pragma overrides, order-sensitive duplicate settings, mixed pragma-plus-attribute precedence, and restoration to the translation-unit default of `tu4` (`tune=z10`).

## Important APIs/data structures
- `__attribute__ ((target ("tune=z13")))` and `__attribute__ ((target ("tune=z10")))` are the attribute-side controls.
- `#pragma GCC target ("tune=z13")`, `#pragma GCC target ("tune=z10")`, and `#pragma GCC reset_options` are the pragma-side controls.
- Empty probe functions are named to encode the expected selected tune state and precedence combination.
- `scan-assembler` checks for `tu7` and `tu4` are the tune-specific signals, while `ar7` stays constant to show that tuning changes do not alter the architecture selection.

## Control flow
The test records the default tune first, then walks through attribute-only and pragma-only overrides, duplicate ordered settings where the last tune wins, and mixed cases where the in-scope pragma and function attribute disagree. The final default probe verifies that resets return later functions to the original `tune=z10` state.

## Dependencies
It depends on DejaGnu, `target_attribute` support, and the S/390 backend using `-mdebug` to emit per-function option summaries. The baseline configuration is `-m31 -march=z13 -mtune=z10 -mzvector -mwarn-dynamicstack -mhard-float`.

## Integration points
This file connects GCC's target-option parsing and per-function option merge logic to the S/390 scheduler-tuning selection recorded in assembly metadata. It is also a safeguard for the distinction between `-march` and `-mtune`, since the architecture marker remains fixed while only the tune marker changes.

## Risks
The test does not prove scheduling or performance effects of tuning changes; it only checks selected tune metadata. It is also sensitive to backend encoding changes for tune names, because the scanner expects `tu4` and `tu7` specifically.

## Test/build signals
Successful assembly plus matching `tu4`/`tu7` scans are the core pass criteria. Stable `ar7`, `ss4096`, and other non-tune markers provide evidence that the override logic changed only the tune field and that `reset_options` restored the default after each pragma block.
