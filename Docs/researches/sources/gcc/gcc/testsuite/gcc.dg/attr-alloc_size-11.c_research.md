# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-11.c

## Purpose
This compile-only testcase documents known warning behavior for anti-ranges that GCC still cannot model precisely. Rather than demanding silence, it encodes the warnings currently expected when range information is missing or incomplete.

## Important APIs/Data Structures
- `The same `TEST(T, min, max)` anti-range generator used to build one function per range shape.`
- `Explicit comments calling out cases that still fail because GCC lacks some range information.`
- `Warnings that document both oversize and negative anti-range interpretations.`

## Control Flow
Each generated helper manipulates its input into an anti-range and forwards it to an `alloc_size(1)` allocator. The attached warning annotations capture the currently observed oversize or negative-range interpretation for each case, including some comments that note the missing-range-information bug being exercised.

## Dependencies
Important harness options: `dg-options "-O2 -Walloc-size-larger-than=12 -ftrack-macro-expansion=0" `.

## Integration Points
It is both a regression test and a living specification of current value-range limitations in the `alloc_size` warning machinery. The opening source comment frames the testcase as: Verify that -Walloc-size-greater-than doesn't cause false positives for anti-ranges.  Note that not all of the statements below result in the argument being represented as an anti-range.  { dg-do compile } { dg-options "-O2 -Walloc-size-larger-than=12 -ftrack-macro-expansion=0" }.

## Risks
This file intentionally sits on unstable territory. Improvements to range analysis may legitimately remove warnings, while regressions may change their shape or broaden them.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 16 expected warning annotation(s).
