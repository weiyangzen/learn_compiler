# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mov_b.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for predicate move-with-zeroing on byte predicates. It verifies that `svmov_b_z` and overloaded `svmov_z` fold to the expected predicate `and` idiom instead of expanding into a longer helper sequence.

## Important APIs/Data Structures
The only user-facing APIs are `svmov_b_z` and `svmov_z`, wrapped by `TEST_UNIFORM_P`. The important data structures are predicate registers rather than vector data registers: the wrappers manipulate `p0`, `p1`, and `p3` directly.

## Control Flow
The file contains just two straight-line wrappers: a tied case where the destination predicate is also an input, and an untied case where source and destination differ. The regexes intentionally allow the legal operand orderings of the canonical predicate `and` lowering.

## Dependencies
The only explicit dependency is `test_sve_acle.h` for the predicate harness and ACLE declarations. Build/test integration is the standard DejaGnu assembly-body check via `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
This source sits at the interface between ACLE predicate APIs and backend predicate-logic canonicalization. Because the typed and overloaded forms share the same wrapper, frontend overload behavior and backend lowering are validated together.

## Risks
Predicate moves admit several equivalent lowerings, so the main regression risk is canonicalization drift away from the `and` form accepted here. The tied case also guards against unnecessary predicate copying.

## Test/Build Signals
The primary signal is `check-function-bodies` over 2 wrappers. The expected assembly vocabulary is intentionally tiny in this file, which makes failures easy to localize to predicate lowering.

