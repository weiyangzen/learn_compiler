# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-26.c

## Purpose
This file tests the same `small-exec` machinery as `tattr-m31-25.c`, but from the opposite baseline: `-msmall-exec` is enabled at the translation-unit level. The goal is to ensure per-function disables, re-enables, precedence ordering, and reset behavior all work correctly when the default assembly marker is `se1`.

## Important APIs/data structures
- `__attribute__ ((target ("small-exec")))` and `__attribute__ ((target ("no-small-exec")))` are the function-level switches.
- `#pragma GCC target` plus `#pragma GCC reset_options` exercise scoped pragma control.
- Probe functions are organized into default, attribute, pragma, mixed, and end sections.
- `scan-assembler` checks look primarily for `se1` and `se0`, while baseline tokens such as `ar4`, `tu7`, `ps0`, and `mv1` anchor the surrounding state.

## Control flow
The structure is compile-time only: record defaults, toggle with attributes, toggle with pragmas, stack repeated pragmas to prove last-setting precedence, then combine an in-scope pragma with contradictory attributes to show the function-local attribute takes effect. A final default probe confirms that resets return to the `small-exec` baseline.

## Dependencies
The test requires DejaGnu assembly execution, the S/390 `target_attribute` capability, and the option-note path enabled by `-mdebug`. Its baseline is the 31-bit ESA configuration from `-m31 -march=z10 -mtune=z13 -msmall-exec -mbackchain -msoft-float -mmvcle`.

## Integration points
It covers the handshake between GCC's generic target-option parsing and the S/390 backend's per-function state recording. It also relies on the testsuite scanner as the consumer of that state rather than on any runtime artifact.

## Risks
The test does not prove that `small-exec` changes relocation or addressing behavior correctly; it only proves that the chosen per-function state is what the backend reports. Any future reformat of `-mdebug` output could require synchronized updates to the scanner strings.

## Test/build signals
Passing requires assembly success plus exact `scan-assembler` hits for `se1` on default and enabled cases, `se0` on disabled cases, and restored defaults after every `reset_options`. The `fn_default_end` checks are the guard against option leakage across later declarations.
