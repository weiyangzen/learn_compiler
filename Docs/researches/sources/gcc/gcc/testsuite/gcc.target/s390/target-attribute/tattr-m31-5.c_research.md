# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-5.c

## Purpose
This test validates per-function overrides of the numeric S/390 `stack-size=` target option when the translation-unit baseline is `stack-size=4096`. It checks that attributes and pragmas can switch to `2048`, that duplicate settings resolve to the last value, that mixed pragma-plus-attribute combinations honor the function attribute, and that resets restore `ss4096`.

## Important APIs/data structures
- `__attribute__ ((target ("stack-size=4096")))` and `__attribute__ ((target ("stack-size=2048")))` are the attribute interfaces.
- `#pragma GCC target ("stack-size=4096")`, `#pragma GCC target ("stack-size=2048")`, and `#pragma GCC reset_options` are the pragma interfaces.
- Probe functions are grouped into default, attribute, pragma, mixed, and end sections.
- `scan-assembler` uses `ss4096` and `ss2048` as the key data markers, while tokens like `sg0`, `bc2`, `vx1`, and `wd1` verify the rest of the state remains unchanged.

## Control flow
The compile-time sequence records the default state, applies attribute overrides, applies pragma overrides, tests ordered duplicate values in both directions, combines pragmas with contradictory attributes, and finishes with a default-state probe. The numeric option makes the precedence rule explicit because the emitted marker must follow the final selected integer.

## Dependencies
This test depends on DejaGnu assembly execution, the `target_attribute` effective target, and S/390 backend support for recording `stack-size` in `-mdebug` metadata. The baseline is `-m31 -march=z13 -mtune=z10 -mstack-size=4096 -mzvector -mwarn-dynamicstack -mhard-float`.

## Integration points
It exercises the generic target-option parser's handling of key/value options, not just boolean toggles, and the S/390 backend path that serializes those values into assembly metadata. Within the testsuite it acts as a regression for numeric per-function option merging and restoration.

## Risks
The test checks only the recorded `stack-size` metadata, not actual frame allocation or stack overflow behavior. It is also tied to the current `ssNNNN` debug-note encoding, so format changes can cause false failures.

## Test/build signals
Success requires assembly plus exact `scan-assembler` hits for `ss4096` or `ss2048` at every probe function. The `fn_default_end` scan is especially important because it proves later pragma blocks did not leak a changed numeric option into subsequent declarations.
