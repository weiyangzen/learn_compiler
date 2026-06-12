# Research: sources/gcc/gcc/vec-perm-indices.cc

## Purpose
`vec-perm-indices.cc` implements the executable logic for GCC's canonical representation of vector permutation indices. It normalizes permutation vectors across fixed and variable-length vectors, supports expansion/shrinking of element granularity, provides pattern/range queries used by vector optimizers and back ends, and converts between internal permutation objects and `tree`/`rtx` constant vectors.

## Important APIs/Data Structures
- `vec_perm_indices::new_vector`: canonicalizes a permutation vector for a specific number of inputs and elements per input.
- `new_expanded_vector` and `new_shrunk_vector`: convert between coarser and finer element granularities.
- `rotate_inputs`: retargets the same logical permutation to a different input ordering.
- Query helpers:
  - `series_p` detects interleaved arithmetic-series structure.
  - `all_in_range_p` checks whether all selected elements stay within a subrange.
- Conversion helpers:
  - `tree_to_vec_perm_builder`
  - `vec_perm_indices_to_tree`
  - `vec_perm_indices_to_rtx`
- Selftests: `test_vec_perm_12`, `vec_perm_indices_cc_tests`.

## Control Flow
1. `new_vector` initializes metadata (`m_ninputs`, `m_nelts_per_input`) and chooses whether to preserve the builder encoding directly or expand it to a constant-length canonical form. It clamps every element modulo the logical input width and propagates stepped encodings using clamped deltas.
2. `new_expanded_vector` multiplies each original element by `factor` and emits contiguous subindices for each split piece.
3. `new_shrunk_vector` performs the inverse only when each `factor`-sized batch is consecutive and aligned to `factor`. It rejects incompatible pattern counts, element counts, or batch shapes.
4. `rotate_inputs` adds an input-sized offset to each encoded element and reclamps.
5. `series_p` first checks the base element, then walks the series in pattern-sized cycles, validating the step relation even for partially encoded background elements.
6. `all_in_range_p` checks leading explicit elements and, for stepped encodings, reasons about the entire extrapolated series using both positive-step and wrapped-negative-step interpretations.
7. Conversion functions bridge to GCC constant-vector forms: `tree_to_vec_perm_builder` parses `VECTOR_CST`, while `vec_perm_indices_to_tree` and `vec_perm_indices_to_rtx` rebuild tree/RTL vector constants from the canonical indices.

## Dependencies
- Includes `vec-perm-indices.h` and depends on the `vec_perm_builder` encoding type.
- Uses GCC tree and RTL vector-building helpers: `tree-vector-builder.h`, `rtx-vector-builder.h`, `fold-const.h`, `emit-rtl.h`.
- Relies on poly-int arithmetic (`poly_uint64`, `poly_int64`) and helper predicates such as `multiple_p`, `known_ge`, `known_in_range_p`, and `exact_div`.
- Selftests use `selftest.h`.

## Integration Points
- Tree-level vector operations can parse or build `VEC_PERM_EXPR` selectors through the tree conversion helpers.
- RTL expansion and target lowering can materialize permutation constants with `vec_perm_indices_to_rtx`.
- Vector canonicalization here complements the generic pattern compression logic in `vector-builder.h`.

## Risks
- Variable-length vectors require careful reasoning about canonical wrapped vs. unwrapped forms; `new_vector` explicitly diverges between constant and non-constant lengths.
- `new_shrunk_vector` is intentionally conservative and rejects many cases; callers must handle failure without assuming shrinkability.
- `all_in_range_p` depends on poly-int range algebra for wrapped steps; subtle arithmetic mistakes would misclassify legality of target shuffles.

## Test/Build Signals
- `#if CHECKING_P` selftests exercise `series_p` across multiple interleaving and stepping patterns in `test_vec_perm_12`.
- Successful compilation also requires consistency with tree and RTL vector-builder APIs, since this file converts in both directions.

