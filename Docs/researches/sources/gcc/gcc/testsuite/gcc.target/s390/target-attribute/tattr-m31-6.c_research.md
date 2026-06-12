# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-6.c

## Purpose
This file is the inverse `stack-size=` regression: the translation unit starts with `stack-size=2048`, and the test ensures per-function attributes and pragmas can switch to `4096` or back to `2048`, obey last-setting precedence, and restore the default `ss2048` state after resets.

## Important APIs/data structures
- `__attribute__ ((target ("stack-size=2048")))` and `__attribute__ ((target ("stack-size=4096")))` are the function-level controls.
- `#pragma GCC target ("stack-size=2048")`, `#pragma GCC target ("stack-size=4096")`, and `#pragma GCC reset_options` are the pragma-level controls.
- Empty probe functions isolate metadata capture from code generation side effects.
- `scan-assembler` checks on `ss2048` and `ss4096` are the primary state observations, with stable side markers like `ar4`, `tu7`, `mv1`, and `wd0`.

## Control flow
The file follows the full test shape: baseline probe, attribute-only overrides, pragma-only overrides, ordered duplicate value tests, mixed pragma-plus-attribute precedence cases, and end-of-file restoration checks. Numeric order-sensitive cases make it clear that the final selected key/value pair is what the backend records.

## Dependencies
It depends on DejaGnu assembly testing, non-`lp64` S/390 support with `target_attribute`, and backend `-mdebug` output. The baseline options are `-m31 -march=z10 -mtune=z13 -mstack-size=2048 -mbackchain -msoft-float -mmvcle -mesa`.

## Integration points
This regression exercises the S/390 handling of numeric per-function target options and the merge logic shared by attributes and pragmas. It also protects the interaction between scoped option changes and later declarations by relying on repeated resets and a final default probe.

## Risks
The test does not observe actual frame sizes or runtime stack behavior, only the recorded option metadata. It is therefore a precise regression for option selection and restoration, but not for downstream codegen semantics beyond that metadata.

## Test/build signals
Passing means the file assembles and every `scan-assembler` check finds the expected `ss2048` or `ss4096` token at the right function label. Stable matches on the surrounding default markers and the final `fn_default_end` probe show that only the intended numeric option changed and that it was later restored.
