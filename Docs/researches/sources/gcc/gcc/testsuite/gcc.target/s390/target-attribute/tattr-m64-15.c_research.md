# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-15.c

## Purpose
This file verifies LP64 per-function control of the `hard-dfp` target option when the command-line baseline is `-mhard-dfp`. It checks that attributes and pragmas can disable decimal floating-point support for selected functions, keep it enabled elsewhere, and resolve repeated `hard-dfp` / `no-hard-dfp` settings according to final occurrence.

## Important APIs/Data Structures
- `__attribute__ ((target ("hard-dfp")))` and `__attribute__ ((target ("no-hard-dfp")))`.
- `#pragma GCC target ("hard-dfp")`, `#pragma GCC target ("no-hard-dfp")`, and `#pragma GCC reset_options`.
- DejaGnu assembly scans for `hd1` and `hd0`.
- Function-local assembly annotations act as the observable state.

## Control Flow
`fn_default_start` confirms the baseline `hd1` state. Attribute-based functions then switch to `hd0`, retain `hd1`, and exercise both repeated-order combinations to prove precedence. The pragma section reproduces the same pattern and resets to the baseline after each scoped override block. Later mixed declarations combine pragma and attribute overrides to test conflict resolution across both mechanisms.

## Dependencies
- GCC s390 LP64 backend with decimal-floating-point option handling.
- DejaGnu testsuite support and `target_attribute` effective-target logic.
- `-save-temps -mdebug` assembly emission so `hd` markers are available.
- Stable backend annotation conventions.

## Integration Points
- Part of the systematic s390 target-option coverage; this file focuses on decimal floating-point enablement.
- Exercises compiler infrastructure that threads function-local target flags from frontend annotations into backend state.
- The `hd` markers align with the same summary format used across the directory.

## Risks
- The test does not inspect generated DFP instructions or ABI details, only the propagated option state.
- Marker-format changes would create brittle failures.
- Repetitive structure raises the chance of silent copy-paste mistakes in expected markers.
- Because functions are empty, code paths that require actual floating-point operations are not exercised.

## Test/Build Signals
- Build gate: LP64.
- Baseline flags include `-mhard-dfp`.
- Expected pass: `hd1` for default/reset functions, `hd0` for explicitly disabled cases, and correct last-option precedence in duplicate specifications.
- Unexpected `hd` values indicate regressions in target-option scoping or merge logic.
