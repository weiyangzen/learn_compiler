# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/operator-bitwise.c

## Purpose
This testcase targets `operator-bitwise.c` under the `gcc.dg` harness. It belongs to the fixed-point GCC extension tests and exercises parser, semantic, folding, optimization, or runtime support for `_Fract`, `_Accum`, and `_Sat` constructs. C99 6.5.10: Bitwise AND operator. C99 6.5.11: Bitwise exclusive OR operator. C99 6.5.12: Bitwise inclusive OR operator. Test that these operators do not accept fixed-point operands. Based on the test from ../dfp/. The primary harness action is compile. It is further shaped by options such as -std=gnu99 -ftrack-macro-expansion=0. The visible entry surface is centered on operator_notfor_fixed_point, abort.

## Important APIs/data structures
- Functions or macro-generated entry points: operator_notfor_fixed_point, abort.
- Preprocessor fixtures: OPERATE, BITWISE_OPERATOR.

## Control flow
Execution or semantic triggering flows through operator_notfor_fixed_point, abort. Visible statement flow includes 2 `while`. For negative tests, the effective flow ends at front-end parsing or semantic analysis, where exact diagnostics are the expected outcome.

## Dependencies
Runtime tests use `abort` as the failure signal expected by the DejaGnu run harness. The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu99 -ftrack-macro-expansion=0. `dg-error` contributes invalid operands to binary. This source integrates with the fixed-point testsuite cluster by checking one narrow language or optimizer rule against many fixed-point spellings.

## Risks
The contract includes exact diagnostics, so wording, caret placement, or source-location changes can break the test without a semantic regression. Fixed-point behavior is target-sensitive and easy to perturb with parser, conversion, saturation, or optimizer rewrites.

## Test/build signals
Build/test signal summary: 167 source lines, 8960 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 96 `dg-error` markers, fixed-point language coverage.
