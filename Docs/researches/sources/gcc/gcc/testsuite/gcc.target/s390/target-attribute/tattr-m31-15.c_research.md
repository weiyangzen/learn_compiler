# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-15.c

## Purpose
This case tests per-function control of `hard-dfp` versus `no-hard-dfp` when the translation unit baseline already enables hard DFP. It verifies attribute and pragma handling, rightmost-wins behavior for repeated settings, and precedence when pragma state and a function attribute disagree.

## Important APIs/Data Structures
- `__attribute__((target ("hard-dfp")))` and `("no-hard-dfp")` provide the option changes under test.
- `#pragma GCC target ("hard-dfp")`, `#pragma GCC target ("no-hard-dfp")`, and `#pragma GCC reset_options` cover the scoped equivalent path.
- `dg-options` establishes a z13/z10 31-bit baseline with `-mhard-dfp`, hard float, VX, HTM, packed stack, zvector, and no small exec.
- Assembly debug markers use `hd1` and `hd0` to represent the DFP capability state.

## Control Flow
- The file starts from `fn_default_start`, which should emit `hd1`.
- Attribute-only tests flip the hard DFP state in both directions and verify duplicate-key precedence with both textual orders.
- Pragma-only sections do the same lexically, with resets restoring the baseline between scenarios.
- Mixed cases confirm that a function attribute can preserve or override the active pragma’s DFP state for the individual function.
- `fn_default_end` serves as a final reset sanity check for the original baseline.

## Dependencies
- DejaGnu assemble-only execution in 31-bit non-`lp64` mode.
- GCC `s390` parsing for `hard-dfp` option strings and `-mdebug` marker emission.
- No headers, helper macros, or external libraries.

## Integration Points
- Validates option-merging logic for a floating-point capability flag that can influence instruction availability.
- Checks that only the DFP marker changes; architecture (`ar7`), tune (`tu4`), backchain (`ba0`), float mode (`hf1`), VX (`vx1`), HTM (`ht1`), packed stack (`ps1`), and zvector (`zv1`) stay constant.
- Complements other tests that use the same precedence matrix for different `s390` knobs.

## Risks
- Marker-based validation (`hd1`/`hd0`) can fail if backend debug annotation formats change.
- Empty functions do not prove that DFP instructions are emitted or suppressed correctly under optimization.
- The test covers only binary enable/disable behavior, not mixed interactions with other floating-point switches.

## Test/Build Signals
- Baseline functions should include `hd1`, `hf1`, `vx1`, `ht1`, `ps1`, and `zv1`.
- `no-hard-dfp` cases must switch only the DFP marker to `hd0`.
- Repeated-setting cases verify precedence: `no-hard-dfp,hard-dfp` ends at `hd1`, while `hard-dfp,no-hard-dfp` ends at `hd0`.
- The file is assembled with `-save-temps -mdebug` and gated on `! lp64`.
