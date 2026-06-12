# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-25.c

## Purpose
This test validates per-function control of the `small-exec` option on S/390 when the translation unit starts from `-mno-small-exec`. It confirms that attributes, pragmas, ordered duplicate settings, and mixed pragma-plus-attribute cases all select the expected `se0` or `se1` state without disturbing the rest of the option set.

## Important APIs/data structures
- `__attribute__ ((target ("small-exec")))` and `__attribute__ ((target ("no-small-exec")))` are the core attribute forms.
- `#pragma GCC target ("small-exec")`, `#pragma GCC target ("no-small-exec")`, and `#pragma GCC reset_options` are the pragma forms.
- Empty functions named around `fn_att_*`, `fn_pragma_*`, and `fn_pragma_*_att_*` represent compile-time checkpoints.
- `scan-assembler` on `se0` and `se1` is the main data channel, made available by the file-wide `-mdebug`.

## Control flow
The test captures the default state first, then exercises attribute-only overrides, pragma-only overrides, ordered override lists, mixed precedence between active pragmas and function attributes, and a final end probe. The last-option-wins rule is encoded by paired cases such as `"no-small-exec,small-exec"` versus `"small-exec,no-small-exec"`.

## Dependencies
It depends on a non-`lp64` S/390 environment with the `target_attribute` effective target enabled. The backend baseline from `dg-options` includes `-m31 -march=z13 -mtune=z10 -mno-small-exec -mvx -mhtm -mpacked-stack -mzvector -mzarch`.

## Integration points
The file connects GCC's target-attribute parser and pragma machinery to S/390 per-function option merging. In the testsuite, it is an assembly-based regression that verifies option scoping rather than runtime execution.

## Risks
Only the recorded option state is checked; the test does not validate small-exec code model behavior in relocations or call sequences. It also assumes the backend will continue to encode the state as `se0` and `se1` inside the `-mdebug` metadata.

## Test/build signals
Signals are successful assembly plus exact `scan-assembler` matches for the expected `se0`/`se1` tokens on every probe function. Matching of unrelated defaults such as `ps1`, `zv1`, and `wd1` provides an extra guard against unintended cross-option regressions.
