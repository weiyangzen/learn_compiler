# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-32.c

## Purpose
This file exercises the opposite `warn-dynamicstack` baseline: the translation unit starts with `-mno-warn-dynamicstack`, and the test verifies that per-function attributes and pragmas can enable or disable the warning state, that order determines the winning setting, and that resets restore `wd0`.

## Important APIs/data structures
- `__attribute__ ((target ("warn-dynamicstack")))` and `__attribute__ ((target ("no-warn-dynamicstack")))` are the function-scoped controls.
- `#pragma GCC target` and `#pragma GCC reset_options` are the declaration-scope controls.
- Probe functions named `fn_att_*`, `fn_pragma_*`, and `fn_pragma_*_att_*` model the different precedence combinations.
- `scan-assembler` matches on `wd0` and `wd1` are the direct evidence; stable checks on `ar4`, `tu7`, `ps0`, and `zv0` verify isolation.

## Control flow
Compile-time flow follows the common full-shape pattern: baseline probe, attribute-only toggles, pragma-only toggles, ordered duplicates, mixed pragma-plus-attribute overrides, and a final default-state check. The mixed cases show that a function attribute can override the active no-warning pragma for the single declaration.

## Dependencies
The file requires DejaGnu assembly testing, a non-`lp64` S/390 target with `target_attribute`, and the backend baseline `-m31 -march=z10 -mtune=z13 -mno-warn-dynamicstack -mmvcle -mesa -mbackchain -mdebug`.

## Integration points
It exercises the same front-end and backend option-merge path as `tattr-m31-31.c`, but against the disabled-warning default. It also serves as a regression that declaration-scoped target metadata does not leak after `reset_options`.

## Risks
No actual warnings are produced or checked, so the file cannot catch bugs in the diagnostic emission path if the option metadata still looks correct. Like the rest of this suite, it is also coupled to the exact `-mdebug` string format.

## Test/build signals
Assembly must succeed, and the scanner must find `wd0` on disabled/default cases and `wd1` on enabled cases. The `fn_default_end` checks confirm that option restoration works after all intervening pragma and mixed tests.
