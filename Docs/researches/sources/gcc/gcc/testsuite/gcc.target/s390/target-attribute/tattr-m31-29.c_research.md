# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-29.c

## Purpose
This test focuses only on pragma handling for the S/390 `zvector` option when the translation unit default is already `-mzvector`. It verifies that `#pragma GCC target ("no-zvector")` can temporarily disable the feature, that stacked pragmas obey last-setting precedence, and that `reset_options` and end-of-file behavior restore the default `zv1` state.

## Important APIs/data structures
- `#pragma GCC target ("zvector")` and `#pragma GCC target ("no-zvector")` are the only option-setting interfaces used.
- `#pragma GCC reset_options` is the restoration mechanism under test.
- Empty functions such as `fn_pragma_0`, `fn_pragma_0_1`, and `fn_default_end` are compile-time probes.
- `scan-assembler` on `zv0` and `zv1` is the main observable; the other tokens confirm that only the vector bit changed.

## Control flow
The file has a simpler shape than the mixed tests: it records the default state, applies one pragma override at a time, checks ordered pragma stacks in both directions, resets options between blocks, and ends with a final default probe. There are no function attributes or runtime branches.

## Dependencies
It depends on DejaGnu assembly testing, the S/390 `target_attribute` capability for pragma handling, and the baseline option mix `-m31 -march=z13 -mtune=z10 -mzvector -mzarch -mvx -mhtm -mdebug`.

## Integration points
This file mainly exercises pragma-state management and its handoff into backend per-function target data. It integrates with the assembler scanner by using the backend's `-mdebug` output as the contract for the current `zvector` state.

## Risks
Because there are no attributes here, the file does not cover attribute-versus-pragma precedence. It also cannot confirm actual vector instruction availability; it only confirms that the option-state metadata flips between `zv1` and `zv0`.

## Test/build signals
The test passes if assembly succeeds and all `scan-assembler` checks find the expected `zv1` or `zv0` markers at each probe function, especially after `reset_options` and at `fn_default_end`. A miss would imply broken pragma scoping or changed debug-note formatting.
