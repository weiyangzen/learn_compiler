# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-8.c

## Purpose
This file validates `stack-guard` target-option overrides for s390 in 31-bit mode, but from the opposite baseline used in `tattr-m31-7.c`. The translation unit is compiled with `-mstack-guard=16`, and the test checks that attributes and pragmas can switch individual functions to `stack-guard=0`, restore the default `16`, and resolve duplicate option entries by taking the last one.

## Important APIs/Data Structures
- `__attribute__ ((target ("stack-guard=0")))` and `__attribute__ ((target ("stack-guard=16")))` provide per-function overrides.
- `#pragma GCC target ("stack-guard=...")` and `#pragma GCC reset_options` test scoped option mutation and reset behavior.
- DejaGnu directives drive the test:
  - `dg-do assemble`
  - `dg-require-effective-target target_attribute`
  - `dg-final { scan-assembler ... }`
- The only "data" in the file is the set of expected assembly markers (`sg16`, `sg0`, plus unchanged baseline markers for other options).

## Control Flow
The test first establishes the baseline with `fn_default_start`, expecting `sg16`. It then alternates attribute-based functions that force `sg0`, force `sg16`, and repeat the same option twice in opposite orders to prove that the rightmost value controls the final state. The pragma section mirrors the same sequence, with `reset_options` ensuring later functions return to the translation-unit defaults. Additional mixed pragma/attribute declarations later in the file extend the same precedence checks across both mechanisms.

## Dependencies
- GCC s390 target support for non-LP64 compilation and `stack-guard` option parsing.
- DejaGnu assembly-scan support.
- Saved temporary assembly and debug output so function-local option summaries are visible.
- `target_attribute` effective-target support.

## Integration Points
- Part of the s390 target-attribute regression suite, complementing the paired file that starts from `stack-guard=0`.
- Exercises compiler logic that clones target-option state per function and merges command-line defaults with pragma and attribute overrides.
- Uses shared assembly marker conventions consumed by many neighboring tests in the same directory.

## Risks
- The file is repetitive, so future edits can easily desynchronize a function name from its expected `scan-assembler` marker.
- It only confirms recorded per-function options, not the actual generated stack-protection code sequences.
- The test depends on exact backend marker strings and on `reset_options` restoring the command-line default rather than a previously overridden state.
- Because it uses a 31-bit-only gate, regressions that appear only under LP64 will not be caught here.

## Test/Build Signals
- Build gate: runs only when `! lp64` is true.
- Build configuration: `-m31 -march=z10 -mtune=z13` with a baseline of `-mstack-guard=16`.
- Positive signal: scanned functions show `sg16` by default, `sg0` where requested, and unchanged side markers for unrelated target options.
- Negative signal: any mismatched `sg` marker or failure to return to baseline after `reset_options` indicates broken option scoping or precedence.
