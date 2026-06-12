# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-14.c

## Purpose
This LP64 test is the inverse-polarity companion to `tattr-m64-13.c`. It starts from `-mbackchain` and verifies that per-function `target` attributes and `#pragma GCC target` can locally disable backchaining, restore the baseline enablement, and apply rightmost-wins ordering for repeated `backchain`/`no-backchain` directives.

## Important APIs/Data Structures
- `__attribute__ ((target ("no-backchain")))` and `__attribute__ ((target ("backchain")))`.
- `#pragma GCC target ("no-backchain")`, `#pragma GCC target ("backchain")`, and `#pragma GCC reset_options`.
- DejaGnu scans for `ba0` and `ba1`.
- No runtime state; function declarations encode test cases.

## Control Flow
The file begins by confirming the baseline `ba1` state. Attribute-based declarations then override selected functions to `ba0`, retain `ba1`, and use reversed duplicate-order strings to check precedence. The pragma section repeats the same scenarios and uses `reset_options` to recover the translation-unit baseline after each scoped override. Mixed pragma/attribute cases later in the file continue the same precedence testing across both override forms.

## Dependencies
- GCC s390 LP64 backend with backchain option support.
- DejaGnu harness and `target_attribute` support.
- Saved temporary assembly with backend option markers.
- Stable `ba` marker encoding.

## Integration Points
- Complements `tattr-m64-13.c` to cover both baseline states of the same boolean option.
- Validates the shared function-specific target-option merge machinery in the compiler.
- Helps detect regressions in the backend debug annotation path used by many s390 target-attribute tests.

## Risks
- It checks the recorded option state, not the actual generated call-frame layout.
- Any change in marker spelling or debug output formatting can break the test.
- Manual repetition across attributes, pragmas, and mixed cases can hide small but important inconsistencies.
- The test is assembly-only and intentionally excludes runtime ABI validation.

## Test/Build Signals
- Gate: LP64 only.
- Baseline configuration includes `-mbackchain`.
- Pass signal: `ba1` on baseline/reset functions and `ba0` where local disabling is requested.
- Fail signal: wrong or missing `ba` markers show precedence or restoration bugs.
