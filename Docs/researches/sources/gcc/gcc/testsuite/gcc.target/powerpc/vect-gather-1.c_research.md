# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vect-gather-1.c

## Purpose
Profitable from Power8 since it supports efficient unaligned load. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Defined functions: `double vmul(INDEXTYPE *rowstart, INDEXTYPE *rowend, double *luval, double *dst)`. Important data structures/constants: macro(s) `INDEXTYPE`.

## Control Flow
Execution is organized around `vmul`. The source contains 1 loop construct, used to enumerate sample inputs, vector lanes, or memory iterations before checking results. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions. The implementation uses 1 explicit `return` statement to hand the computed value back to the harness or caller.

## Dependencies
Harness/target requirements: `dg-options "-Ofast -mdejagnu-cpu=power8 -fdump-tree-vect-details -fdump-tree-forwprop4"`. The file mainly depends on the DejaGnu harness and the compiler options embedded in the test directives.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. Middle-end integration is validated through optimization-dump checks such as `loop vectorized`, `vec_unpack`.

## Risks
Tree-dump checks are coupled to optimizer heuristics and can fail when vectorizer profitability or pass ordering changes.

## Test/Build Signals
Execution mode: `dg-do compile`. Compiler options: `dg-options "-Ofast -mdejagnu-cpu=power8 -fdump-tree-vect-details -fdump-tree-forwprop4"`. Postconditions: `{ dg-final { scan-tree-dump "loop vectorized" "vect" } }`; `{ dg-final { scan-tree-dump-not "vec_unpack" "forwprop4" } }`.
