# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-31.c

## Purpose
This test validates per-function control of the S/390 `warn-dynamicstack` option when the translation-unit baseline already enables it. The regression checks attribute overrides, pragma overrides, duplicate-setting precedence, pragma-plus-attribute precedence, and restoration to the default `wd1` state after resets.

## Important APIs/data structures
- `__attribute__ ((target ("warn-dynamicstack")))` and `__attribute__ ((target ("no-warn-dynamicstack")))` are the function-level switches.
- `#pragma GCC target ("warn-dynamicstack")`, `#pragma GCC target ("no-warn-dynamicstack")`, and `#pragma GCC reset_options` are the pragma-level switches.
- Empty probe functions serve as fixed declaration points where option-state metadata is emitted.
- `scan-assembler` checks on `wd1` and `wd0` are the core data, while unchanged markers such as `vx1`, `ps1`, and `mv0` show containment of the override.

## Control flow
The file starts from a baseline probe, then runs attribute-only checks, pragma-only checks, ordered duplicate cases where the last occurrence wins, mixed pragma-plus-attribute cases, and a final default probe. Each pragma block is terminated by `reset_options` so later functions return to the file-level state.

## Dependencies
It depends on DejaGnu assembly testing, the S/390 `target_attribute` feature, and backend support for option-state recording under `-mdebug`. The baseline options include `-m31 -march=z13 -mtune=z10 -mwarn-dynamicstack -mhard-float -mzvector -mno-mvcle -mzarch`.

## Integration points
This file integrates GCC's target-option parsing and merge logic with the S/390 backend's handling of diagnostic-related per-function options. Within the testsuite, it guards that declaration-scoped target state is preserved and restored independently from unrelated options.

## Risks
The test does not validate whether dynamic-stack warnings actually fire; it validates only whether the backend recorded the per-function warning policy. It is also sensitive to any change in how the backend spells the `wd0` and `wd1` markers in debug output.

## Test/build signals
Pass criteria are successful assembly and exact `scan-assembler` matches for `wd1` or `wd0` at each expected function, including the end-of-file restoration probe. Consistency of the other markers helps detect accidental corruption of the broader option state.
