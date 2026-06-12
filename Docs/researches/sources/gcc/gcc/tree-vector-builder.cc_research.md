# Research: sources/gcc/gcc/tree-vector-builder.cc

## Purpose
This implementation file provides the executable parts of `tree_vector_builder`, a small helper that materializes GCC `VECTOR_CST` tree constants from the generic encoding logic inherited from `vector_builder<tree, tree, tree_vector_builder>`. In practice it converts an analyzed sequence of scalar `tree` constants into GCC's compact encoded vector-constant form and emits a `VECTOR_CST` node with the requested vector type.

## Important APIs/Data Structures
- `tree_vector_builder::apply_step(tree base, unsigned int factor, const wide_int &step)`: reconstructs an element value as `base + factor * step`, returning a `tree` constant of the base element type via `wide_int_to_tree`.
- `tree_vector_builder::build()`: finalizes the parent builder state, allocates a vector constant with `make_vector`, installs `m_type` as `TREE_TYPE`, and copies the encoded element buffer into `VECTOR_CST_ENCODED_ELTS`.
- `tree_vector_builder`: defined in the paired header and specialized for `tree` elements and vector-tree output.
- GCC tree/vector primitives used directly here: `TREE_TYPE`, `make_vector`, `VECTOR_CST_ENCODED_ELTS`, `wide_int_to_tree`, `pow2p_hwi`, and `exact_log2`.

## Control Flow
The file is linear and has only two methods.

`apply_step` is invoked by the generic parent builder when it wants the derived class to synthesize a later element from a representative base element plus an arithmetic step. The method converts the base `tree` to `wide_int`, applies the scaled step, and converts the result back to a `tree` constant in the original scalar type.

`build` is the terminal path. It first calls `finalize()` on the base `vector_builder`, which means the encoded pattern/step representation must already be complete. It then asserts that the number of patterns is a power of two, creates the vector constant object using `make_vector(exact_log2(npatterns()), nelts_per_pattern())`, stores the final vector type in `TREE_TYPE`, and bulk-copies the encoded element array from the builder's backing storage into the `VECTOR_CST` payload.

## Dependencies
- Internal GCC headers: `config.h`, `system.h`, `coretypes.h`, `tree.h`, `fold-const.h`, and `tree-vector-builder.h`.
- Generic vector-constant encoding behavior comes from the inherited `vector_builder` template in the header chain.
- Arithmetic relies on `wide_int` helpers from GCC's constant-folding infrastructure.

## Integration Points
- This file is the execution half of `tree-vector-builder.h`; the header supplies the policy hooks that drive the generic base template while this file supplies the two non-inline operations.
- Any GCC component that needs to build `VECTOR_CST` nodes from scalar element streams can use `tree_vector_builder` and eventually land in `build()`.
- The power-of-two assertion on `npatterns()` shows an implicit contract with the upstream encoding logic in `vector_builder`: by the time code reaches `build`, the pattern layout must already be normalized into GCC's accepted encoded form.

## Risks
- `build()` trusts `finalize()` and the parent builder's accounting. If encoded element counts or pattern counts are inconsistent, the raw `memcpy` into `VECTOR_CST_ENCODED_ELTS` would be the critical point.
- `apply_step()` only performs integer-style reconstruction; if callers or future template policy changes allowed unsupported element kinds, the arithmetic reconstruction would silently become invalid.
- `gcc_assert(pow2p_hwi(npatterns()))` means malformed builder state fails hard in checking builds rather than degrading gracefully.

## Test/Build Signals
- There is no local test harness in this file. The main correctness signals are compile-time type compatibility and the runtime checking assertion in `build()`.
- Inclusion of `fold-const.h` and use of `wide_int_to_tree` indicate this code participates in constant-construction paths that are typically exercised indirectly by GCC vector folding and vectorizer tests.
- The very small implementation surface suggests regressions would usually appear as malformed `VECTOR_CST` creation, assertion failures in checking builds, or downstream vector constant miscompilations rather than as isolated unit-test failures.
