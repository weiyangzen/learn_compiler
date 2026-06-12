# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_align-2.c

## Purpose
This compile-only validation test checks the parser and basic operand rules for `alloc_align`. It ensures GCC diagnoses malformed attribute usage instead of silently accepting it.

## Important APIs/Data Structures
- `Declarations `f1` through `f7` using valid and intentionally invalid `alloc_align` spellings.`
- `Diagnostics cover wrong arity, non-constant operands, zero, and out-of-range parameter positions.`

## Control Flow
Each declaration isolates one case: valid single-argument attributes, missing arguments, too many arguments, non-constant argument, zero position, and a position beyond the parameter list. The harness matches the expected warnings or errors.

## Dependencies
This testcase relies primarily on the default GCC testsuite harness plus the language mode and target support encoded in its `dg-*` directives.

## Integration Points
It exercises the front-end attribute validator for allocator-alignment metadata. The opening source comment frames the testcase as: { dg-do compile }.

## Risks
Attribute validation bugs often come from arity or constant-folding paths, so this file is a useful guard against both.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 2 expected error annotation(s), 3 expected warning annotation(s).
