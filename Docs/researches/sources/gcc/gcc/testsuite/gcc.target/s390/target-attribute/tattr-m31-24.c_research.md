# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-24.c

## Purpose
This file is the inverse of the previous packed-stack test: it starts from a 31-bit S/390 baseline where `-mno-packed-stack` is active and checks that per-function attributes and pragmas can enable `packed-stack`, disable it again, and restore the translation-unit default of `ps0`.

## Important APIs/data structures
- `__attribute__ ((target ("packed-stack")))` and `__attribute__ ((target ("no-packed-stack")))` provide the function-scoped override mechanism.
- `#pragma GCC target` and `#pragma GCC reset_options` provide the pragma-scoped mechanism.
- The probe function set covers default, single override, ordered double override, pragma sequencing, and pragma-plus-attribute combinations.
- The core observable is the `ps0` or `ps1` token found by `scan-assembler`; supporting tokens such as `ar4`, `tu7`, `ss2048`, and `mv1` verify that only the intended bit changes.

## Control flow
The file proceeds from a baseline probe to attribute tests, then pragma tests, then mixed cases. The ordered pairs like `"packed-stack,no-packed-stack"` and `"no-packed-stack,packed-stack"` encode precedence expectations directly, while later default probes verify that resets and scope exits restore the original no-packed-stack configuration.

## Dependencies
This test requires the DejaGnu `target_attribute` feature and a non-`lp64` S/390 target. It depends on the S/390 backend honoring the baseline option mix `-m31 -march=z10 -mtune=z13 -mno-packed-stack -mesa -msoft-float -mmvcle -mdebug`.

## Integration points
It touches GCC's attribute parser, pragma state management, S/390 target-option merge logic, and the backend path that emits option-state markers into assembly. Within the testsuite, it integrates as an assembly-only regression that protects option precedence semantics.

## Risks
The test cannot detect semantic bugs where `packed-stack` changes code generation incorrectly but the debug marker still flips. It is also vulnerable to harmless debug-format churn, which would look like a regression even if the actual option handling still works.

## Test/build signals
The file passes when all expected `ps0` and `ps1` scans succeed and all baseline markers remain stable across the different functions. The end-of-file default probe is especially important because it catches pragma-state leakage after `reset_options`.
