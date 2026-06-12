# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/struct-union.c

## Purpose
This testcase targets `struct-union.c` under the `gcc.dg` harness. It belongs to the fixed-point GCC extension tests and exercises parser, semantic, folding, optimization, or runtime support for `_Fract`, `_Accum`, and `_Sat` constructs. C99 6.5.2.3 Structure and union members. If the first expression has qualified type, the result has the so-qualified version of the type of the designated member. Based on the test from ../dfp/. The primary harness action is compile. It is further shaped by options such as -O -Wall. The visible entry surface is centered on g, h, f.

## Important APIs/data structures
- Functions or macro-generated entry points: g, h, f.
- Structs declared locally: s, sv.
- Unions declared locally: u.

## Control flow
Execution or semantic triggering flows through g, h, f. Visible statement flow includes 2 `return`. For negative tests, the effective flow ends at front-end parsing or semantic analysis, where exact diagnostics are the expected outcome.

## Dependencies
The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O -Wall. `dg-error` contributes assignment of member 'f' in read-only object, assignment of member 'lf' in read-only object, assignment of read-only member, lvalue required. This source integrates with the fixed-point testsuite cluster by checking one narrow language or optimizer rule against many fixed-point spellings.

## Risks
The contract includes exact diagnostics, so wording, caret placement, or source-location changes can break the test without a semantic regression. Fixed-point behavior is target-sensitive and easy to perturb with parser, conversion, saturation, or optimizer rewrites.

## Test/build signals
Build/test signal summary: 63 source lines, 1792 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 12 `dg-error` markers, fixed-point language coverage.
