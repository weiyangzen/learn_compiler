# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-28.c

## Purpose
This file is the inverse `mvcle` regression: the translation unit starts with `-mmvcle`, and the test ensures per-function attributes and pragmas can still force `mv0` or keep `mv1` correctly. It also verifies ordered override semantics and reset-to-default behavior when the default is enabled rather than disabled.

## Important APIs/data structures
- `__attribute__ ((target ("mvcle")))` and `__attribute__ ((target ("no-mvcle")))` drive function-local overrides.
- `#pragma GCC target` and `#pragma GCC reset_options` drive declaration-scope overrides.
- The probe functions are compile-only markers used to interrogate backend state via `-mdebug`.
- `scan-assembler` looks for `mv1` on default and enable cases and `mv0` on disable cases, with side checks on `ar4`, `tu7`, `ps0`, and `wd0`.

## Control flow
The file walks through the same sequence as other full-shape tests: default probe, attribute-only cases, pragma-only cases, ordered overrides, mixed pragma-plus-attribute precedence, and a final default probe. The mixed section demonstrates that contradictory attributes can override the active pragma for one declaration without changing subsequent defaults.

## Dependencies
It relies on DejaGnu's assembly-only path and the `target_attribute` effective target. The baseline from `dg-options` is the 31-bit ESA setup `-m31 -march=z10 -mtune=z13 -mmvcle -mbackchain -msoft-float -mno-zvector -mno-warn-dynamicstack -mdebug`.

## Integration points
This regression exercises the option-state merge logic used when GCC lowers declarations into S/390 backend data. It also integrates with the testsuite scanner layer by treating assembly metadata as the stable contract for per-function option state.

## Risks
The test does not validate MVCLE instruction selection or runtime correctness. It assumes the backend continues to emit readable `mv0`/`mv1` metadata under `-mdebug`, so a purely cosmetic debug-output change would require test updates.

## Test/build signals
Passes require assembly success and exact `scan-assembler` matches at every default, override, mixed, and end probe. Restoration checks after `reset_options` are central because they prove pragma state is scoped rather than sticky.
