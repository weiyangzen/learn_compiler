# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/versioned-copy-loop.c

## Purpose
Verify that a pure copy loop with a vectorization factor of two that requires alignment will not be vectorized.  See the cost model hooks in rs6000.c. Primary operation(s): `memcpy`. This is a compile-only probe whose real oracle is encoded in DejaGnu scan directives rather than observable program output.

## Important APIs/Data Structures
Key builtin/intrinsic calls: `memcpy`. Defined functions: `void foo(void *dstPtr, const void *srcPtr, void *dstEnd)`.

## Control Flow
Execution is organized around `foo`. The source contains 2 loop constructs, used to enumerate sample inputs, vector lanes, or memory iterations before checking results. For compile-only coverage, correctness is enforced by DejaGnu `dg-final` scans instead of by runtime assertions.

## Dependencies
Harness/target requirements: `dg-options "-O3 -mvsx -fdump-tree-vect-details"`; `dg-require-effective-target powerpc_vsx`. The file mainly depends on the DejaGnu harness and the compiler options embedded in the test directives.

## Integration Points
The file is consumed by the GCC DejaGnu testsuite as a target-specific regression test. Middle-end integration is validated through optimization-dump checks such as `vectorized 0 loops`.

## Risks
Tree-dump checks are coupled to optimizer heuristics and can fail when vectorizer profitability or pass ordering changes. This loop-optimization check can regress when the cost model or alias/alignment reasoning changes, even if scalar semantics remain correct.

## Test/Build Signals
Execution mode: `dg-do compile`. Compiler options: `dg-options "-O3 -mvsx -fdump-tree-vect-details"`. Target gating: `dg-require-effective-target powerpc_vsx`. Postconditions: `{ dg-final { scan-tree-dump-times "vectorized 0 loops" 1 "vect" } }`.
