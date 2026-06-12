# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dupq_b64.c

## Purpose
Checks multi-lane predicate pattern construction for `dupq_b64.c` using `svdupq_n_b64`/`svdupq_b64`. Instead of duplicating a single scalar, these tests ask the compiler to synthesize a fixed boolean pattern over one 128-bit chunk and then replicate it across the scalable vector.

## Important APIs/data structures
Uses `TEST_UNIFORM_P` around `svdupq_n_b64` and overloaded `svdupq_b64`. The central data structure is `svbool_t`, but the input contract is a tuple of per-lane booleans whose count depends on the predicate granularity.

## Control flow
Each function encodes one representative bit pattern. Simple all-zero or all-one patterns expect `pfalse`/`ptrue`; mixed patterns expect `trn1`, `not`, or compare-based synthesis; patterns that cannot be built cheaply from immediates fall back to materializing a constant and comparing it against zero. The regex comments often allow two equivalent instruction orderings with alternation blocks.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. These files rely on the backend’s predicate-combine and pattern-synthesis logic rather than ordinary vector duplication instructions.

## Integration points
They provide low-level coverage for the ACLE `svdupq_b*` family, which is essentially a pattern-constructor API over predicates. This is separate from the scalar boolean duplication tested by `dup_b*`.

## Risks
Predicate synthesis is sensitive to optimization choices, especially when multiple equivalent sequences exist. The regex comments already account for some reordering, but a new canonicalization can still invalidate expectations. Width-specific lane packing errors would also be easy to introduce here.

## Test/build signals
Compile-only tests. A pass means each declared pattern is recognized and emitted as one of the allowed assembly sequences in the comment block.
