# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-12.c

## Purpose
This LP64 s390 test validates `warn-framesize` overrides from the inverse baseline of `-mwarn-framesize=512`. It ensures that functions can locally revert to `0`, retain `512`, and that duplicate `warn-framesize` entries in attributes or pragmas honor the last specified value.

## Important APIs/Data Structures
- `__attribute__ ((target ("warn-framesize=0")))` and `__attribute__ ((target ("warn-framesize=512")))`.
- `#pragma GCC target ("warn-framesize=...")` and `#pragma GCC reset_options`.
- DejaGnu `scan-assembler` directives matching `wf0` and `wf512`.
- Function declarations serve as the unit of option-state validation.

## Control Flow
The file begins with a baseline function that must show `wf512`. Attribute-based cases then switch individual functions to `wf0`, keep `wf512`, and test both repeated-order combinations. The pragma section repeats the same pattern and confirms that `reset_options` restores the translation-unit default. Later combined pragma/attribute declarations check that the compiler resolves conflicts consistently when both forms are used together.

## Dependencies
- GCC s390 LP64 backend with support for frame-size warning threshold options.
- DejaGnu and the `target_attribute` effective target.
- Temporary assembly/debug emission containing the `wf` markers.
- The common s390 marker infrastructure used throughout this test directory.

## Integration Points
- Paired with `tattr-m64-11.c` to cover both baseline polarities for `warn-framesize`.
- Exercises target-option state propagation from command line through pragma and attribute layers into per-function backend settings.
- Contributes regression coverage for the backend's function-specific annotation output.

## Risks
- It does not test actual warning emission because the functions are empty.
- False positives are possible if only marker text changes.
- The repetitive pattern can conceal copy-paste maintenance errors.
- Reset semantics are assumed to return to command-line defaults, so any future redesign of pragma scoping could require coordinated test updates.

## Test/Build Signals
- Gate: LP64 only.
- Baseline flags include `-mwarn-framesize=512`.
- Expected pass: `wf512` for baseline/reset functions and `wf0` on overridden ones where requested.
- Expected fail: mismatched markers reveal incorrect override application or precedence handling.
