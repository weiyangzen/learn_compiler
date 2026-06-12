# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/permute_4.c

## Purpose
This compile-only file tests the same AArch64 permute recognition as the earlier `permute_*` cases, but it starts from GIMPLE `__VEC_PERM` on predicate vectors instead of from C `__builtin_shufflevector` on data vectors. The goal is to prove that the mid-end and back end preserve recognizable predicate permutations all the way through code generation.

## Important APIs/Data Structures
Important APIs are the fixed-size predicate typedef `vbool`, the byte-typed literal helper `vint8`, and six `__GIMPLE` functions such as `uzp1_h`, `trn1_d`, and `zip2_s`. The important data structure is the literal permutation vector provided to `__VEC_PERM`.

## Control Flow
Each function creates a local `vbool z`, assigns it the permuted result, and returns it. There is no branching; the DejaGNU comments specify the exact predicate permute instruction that should survive lowering.

## Dependencies
Dependencies are `-fgimple`, fixed-size SVE predicate types, the internal `__VEC_PERM` representation, and little-endian AArch64 predicate permute lowering. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-options "-O -msve-vector-bits=256 -fgimple" }; { dg-final { check-function-bodies "**" "" "" { target { le } } } }

## Integration Points
This file integrates GIMPLE-level vector permutation semantics with the AArch64 predicate instruction selector. It is valuable because predicate vectors often take different lowering paths than ordinary data vectors.

## Risks
The use of `__GIMPLE` makes the test sensitive to internal compiler representation changes as well as to final instruction selection. Any refactor of predicate permute lowering could require synchronized test maintenance.

## Test/Build Signals
Test signals are compile-only body scans under `-O -msve-vector-bits=256 -fgimple`, with regexes expecting exact predicate ZIP/TRN/UZP instructions. File directives: { dg-options "-O -msve-vector-bits=256 -fgimple" }; { dg-final { check-function-bodies "**" "" "" { target { le } } } }

