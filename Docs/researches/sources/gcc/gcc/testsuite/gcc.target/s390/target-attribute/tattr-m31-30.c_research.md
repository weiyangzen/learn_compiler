# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-30.c

## Purpose
This file is the pragma-only counterpart to `tattr-m31-29.c`: it verifies `zvector` enable/disable behavior when the translation-unit default is `-mno-zvector`. The test ensures pragma toggles, ordered pragma precedence, and `reset_options` all behave correctly when the default vector state is `zv0`.

## Important APIs/data structures
- `#pragma GCC target ("no-zvector")` and `#pragma GCC target ("zvector")` are the only state-changing APIs used.
- `#pragma GCC reset_options` is used after each pragma block to restore the file-level baseline.
- The probe functions are empty declarations that capture the current option state.
- `scan-assembler` looks for `zv0` or `zv1`, with stable checks on markers like `tu7`, `ss2048`, `mv1`, and `wd0`.

## Control flow
The file takes a baseline snapshot, applies `no-zvector` and `zvector` pragmas in isolation, applies both orderings of stacked pragmas to demonstrate last-setting-wins behavior, resets after each block, and ends with a final default-state probe. There is no attribute coverage here.

## Dependencies
It depends on DejaGnu assembly execution, `target_attribute` support for pragmas, and the S/390 backend baseline `-m31 -march=z10 -mtune=z13 -mno-zvector -mmvcle -mesa -msoft-float -mdebug`.

## Integration points
This regression sits on the interface between pragma state tracking in the front end and per-function target-option recording in the S/390 backend. It uses the assembler scanner as the consumer of the backend's debug metadata rather than any runtime observable.

## Risks
It does not cover attribute handling or any real vector code generation. As with the other metadata-driven tests, debug-output churn could break the scanner strings without representing a semantic regression in option handling.

## Test/build signals
The build must assemble successfully, and each probe function must expose the expected `zv0` or `zv1` marker. The end-of-file default check is the strongest signal that `reset_options` and scope restoration are functioning correctly.
