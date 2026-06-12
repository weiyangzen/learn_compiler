# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-18.c

## Purpose
This LP64 test is the inverse baseline for floating-point mode overrides, starting from `-msoft-float`. It validates that s390 function-specific attributes and pragmas can enable `hard-float`, restore `soft-float`, and resolve repeated directives by taking the final occurrence.

## Important APIs/Data Structures
- `__attribute__ ((target ("soft-float")))` and `__attribute__ ((target ("hard-float")))`.
- `#pragma GCC target ("soft-float")`, `#pragma GCC target ("hard-float")`, and `#pragma GCC reset_options`.
- DejaGnu marker checks on `hf0` and `hf1`.
- No dynamic data structures; the relevant state is encoded in compiler option summaries.

## Control Flow
The test starts with `fn_default_start`, which must emit the `hf0` marker. Attribute cases then enable `hf1`, keep `hf0`, and exercise both duplicate-order combinations to verify last-wins behavior. The pragma section follows the same pattern and restores the original baseline after each override block via `reset_options`. The final mixed cases combine pragma and attribute overrides on the same declarations to validate cross-mechanism precedence.

## Dependencies
- GCC s390 LP64 support for soft/hard floating-point mode selection.
- DejaGnu and `target_attribute`.
- `-save-temps -mdebug` so assembly markers remain visible.
- Stable backend annotation format for `hf` states.

## Integration Points
- Companion to `tattr-m64-17.c`, together covering both baseline polarities for float-mode overrides.
- Exercises per-function target-option handling shared across frontend annotations and backend code generation state.
- Contributes to the uniform test matrix under `gcc.target/s390/target-attribute`.

## Risks
- It confirms propagated mode bits rather than actual instruction or calling-convention changes.
- Any backend annotation change can trigger brittle test failures.
- Large repeated sections make maintenance errors more likely.
- Runtime interoperability between hard-float and soft-float code is outside the file's scope.

## Test/Build Signals
- Gate: LP64 only.
- Baseline options include `-msoft-float`.
- Expected pass: `hf0` on default/reset functions and `hf1` on locally enabled hard-float functions.
- Unexpected `hf` markers indicate regressions in override ordering or state restoration.
