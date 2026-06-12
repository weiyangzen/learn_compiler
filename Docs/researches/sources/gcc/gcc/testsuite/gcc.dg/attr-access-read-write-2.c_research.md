# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-read-write-2.c

## Purpose
This compile-only testcase checks how GCC merges `read_write` access attributes across multiple declarations, including mismatches against `write_only` and mismatches in the presence or value of a size operand.

## Important APIs/Data Structures
- `Macros `RW(...)` and `WO(...)` for `read_write` and `write_only` access modes.`
- `Pairs and chains of redeclarations that intentionally agree, disagree on mode, or disagree on the presence/value of a size index.`
- `A long high-arity function used to check multiple attribute-position mismatches in one declaration family.`

## Control Flow
The early declarations focus on one or two pointer positions to establish the merging rules. The long `frw1_w3_rw5...` family then stresses repeated mode comparisons across many positional operands, with one warning expected for each position that changes meaning.

## Dependencies
Important harness options: `dg-options "-Wall -ftrack-macro-expansion=0" `.

## Integration Points
It targets declaration-merging logic and the internal representation of access metadata for multi-parameter functions. The opening source comment frames the testcase as: PR middle-end/83859 - attribute to establish relation between parameters for buffer and its size Test to verify the handling of attribute read_only combining multiple declarations of the same function. { dg-do compile } { dg-options "-Wall -ftrack-macro-expansion=0" }.

## Risks
This file is large because attribute-merging bugs often hide in position bookkeeping. Changes to how GCC canonicalizes repeated attributes can affect many expected warnings at once.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 13 expected warning annotation(s).
