# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-22.c

## Purpose
This test verifies that the S/390 `vx` target option can be toggled per function in 31-bit mode through both `__attribute__((target(...)))` and `#pragma GCC target`, and that the last option in a comma-separated list wins. It also checks that `#pragma GCC reset_options` restores the translation-unit baseline of `-mno-vx`.

## Important APIs/data structures
- `__attribute__ ((target ("vx")))` and `__attribute__ ((target ("no-vx")))` are the primary per-function APIs under test.
- `#pragma GCC target ("vx")`, `#pragma GCC target ("no-vx")`, and `#pragma GCC reset_options` exercise the pragma path.
- Empty probe functions such as `fn_att_1`, `fn_pragma_1_0`, and `fn_pragma_0_att_1` act as compile-time test points.
- `dg-final { scan-assembler "fn:... vx0|vx1" }` checks the option state encoded into assembly because the file is built with `-mdebug`.

## Control flow
There is no runtime behavior; control flow is entirely compile-time. The file records the default state first, then tests attribute-only overrides, pragma-only overrides, repeated pragma stacking where later settings override earlier ones, mixed pragma-plus-attribute cases where the function attribute can override the active pragma, and finally a default-at-end probe to confirm option restoration.

## Dependencies
The test depends on DejaGnu directives `dg-do assemble`, `dg-require-effective-target target_attribute`, and many `scan-assembler` checks. It also depends on the S/390 backend honoring the baseline option set from `dg-options`, especially `-m31`, `-march=z13`, `-mtune=z13`, `-mno-vx`, and `-mdebug`.

## Integration points
This file sits at the boundary between GCC's generic target-attribute/pragma parsing and the S/390 option machinery that carries per-function target state into emitted assembly notes. It also integrates with the testsuite harness by treating the assembly stream, not program output, as the contract.

## Risks
The test is brittle to changes in the `-mdebug` option-note format or the exact `vx0`/`vx1` encodings used by the backend. It validates selection and restoration of the option state, but it does not verify generated vector instructions or runtime behavior.

## Test/build signals
Pass criteria are successful assembly on non-`lp64` S/390 targets plus all `scan-assembler` matches for `vx0` or `vx1` alongside the unchanged baseline markers such as `ar7`, `tu7`, `ss2048`, and `wd0`. Failures would usually indicate broken target-option precedence, missing reset handling, or changed debug-note emission.
