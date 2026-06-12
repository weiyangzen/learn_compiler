# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-4.c

## Purpose
This is the inverse tune regression to `tattr-m31-3.c`: the file-level default is `-mtune=z13`, and the test checks that per-function overrides can switch back to `tune=z10` or keep `tune=z13`, with correct last-setting precedence and proper reset behavior.

## Important APIs/data structures
- `__attribute__ ((target ("tune=z10")))` and `__attribute__ ((target ("tune=z13")))` are the attribute controls.
- `#pragma GCC target ("tune=z10")`, `#pragma GCC target ("tune=z13")`, and `#pragma GCC reset_options` are the pragma controls.
- The probe functions deliberately contain no executable logic so only tuning metadata is under test.
- `scan-assembler` looks for `tu4` versus `tu7`, while `ar4` remains fixed because only tuning, not architecture, is supposed to vary.

## Control flow
The file records the default `tu7` state, applies attribute-only and pragma-only tune overrides, uses ordered duplicate settings to prove last-option-wins behavior, tests mixed pragma-plus-attribute precedence, and ends with a default probe that should still read `tu7`.

## Dependencies
It depends on the DejaGnu S/390 assembly harness and the `target_attribute` effective target. The baseline options are `-m31 -march=z10 -mtune=z13 -msmall-exec -mmvcle -mesa -msoft-float -mdebug`.

## Integration points
This test covers the per-function tune-selection path between front-end target-option parsing and backend metadata emission. It also specifically guards the separation between the architecture marker `ar4` and the tune marker `tu4`/`tu7`.

## Risks
The file cannot confirm schedule quality or performance effects from tune changes. It depends on stable symbolic tune encodings in `-mdebug`, so backend renaming of those tokens would require synchronized test maintenance.

## Test/build signals
Passes are successful assembly plus exact `scan-assembler` matches for `tu4` and `tu7` on the appropriate functions, with unchanged values for the non-tune markers. The mixed and end probes provide the strongest evidence that tune overrides are scoped correctly.
