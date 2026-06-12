# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-23.c

## Purpose
This test checks per-function control of the S/390 `packed-stack` option when the file-level default is enabled with `-mpacked-stack`. It proves that attributes, pragmas, repeated option lists, and pragma-plus-attribute combinations can force either `ps1` or `ps0`, while `reset_options` returns later functions to the default packed-stack state.

## Important APIs/data structures
- `__attribute__ ((target ("packed-stack")))` and `__attribute__ ((target ("no-packed-stack")))` are the attribute-side interfaces.
- `#pragma GCC target ("packed-stack")`, `#pragma GCC target ("no-packed-stack")`, and `#pragma GCC reset_options` cover the pragma side.
- The probe functions are intentionally empty so the test isolates option metadata rather than code generation side effects.
- `scan-assembler` checks for `ps1` and `ps0` are the key data points, with companion checks confirming that unrelated defaults such as `vx1`, `zv1`, and `wd1` stay unchanged.

## Control flow
The test starts from the baseline established by `dg-options`, runs attribute-only cases, pragma-only cases, ordered pragma overrides, mixed pragma-plus-attribute precedence cases, and an end-of-file default check. The repeated-option cases confirm that the last occurrence in the option string or pragma stack determines the final packed-stack state.

## Dependencies
It relies on the DejaGnu S/390 testsuite environment, the `target_attribute` effective-target capability, and backend support for `-mdebug` option annotations. The baseline comes from `-m31 -march=z13 -mtune=z10 -mpacked-stack -mzvector -mzarch`.

## Integration points
The file exercises GCC's generic target-option parser, S/390 option merging logic, pragma state stack, and backend debug-note emission used by the assembler scanner. It is also a regression test for per-function option isolation: one function's override must not leak into the next after a reset.

## Risks
Because the test only inspects debug metadata, it does not confirm actual stack layout changes in generated prologues. It is also sensitive to backend renaming of the packed-stack debug token or reformatting of `fn:` notes emitted under `-mdebug`.

## Test/build signals
Signals are assembly success plus exact `scan-assembler` matches for `ps1` on default and enable cases, `ps0` on disable cases, and restoration of the baseline after each `reset_options`. Consistent matches for the unrelated markers help catch accidental corruption of the broader option state.
