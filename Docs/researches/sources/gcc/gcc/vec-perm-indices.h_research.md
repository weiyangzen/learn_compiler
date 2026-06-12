# Research: sources/gcc/gcc/vec-perm-indices.h

## Purpose
`vec-perm-indices.h` declares the compact abstraction GCC uses for constant vector permutation selectors. Its job is to hide the canonicalization rules for permutation indices while giving vector optimizers and lowerers a stable API for querying length, input count, encoded values, and range/series properties.

## Important APIs/Data Structures
- `typedef int_vector_builder<poly_int64> vec_perm_builder`: the underlying encoding container for permutation elements.
- `class vec_perm_indices`:
  - State: `m_encoding`, `m_ninputs`, `m_nelts_per_input`.
  - Construction: default constructor and `vec_perm_indices(const vec_perm_builder &, unsigned int, poly_uint64)`.
  - Mutation: `new_vector`, `new_expanded_vector`, `new_shrunk_vector`, `rotate_inputs`.
  - Queries: `encoding`, `length`, `ninputs`, `nelts_per_input`, `input_nelts`, `operator[]`, `series_p`, `all_in_range_p`, `all_from_input_p`.
  - Canonicalization helper: `clamp`.
- Conversion declarations:
  - `tree_to_vec_perm_builder`
  - `vec_perm_indices_to_tree`
  - `vec_perm_indices_to_rtx`

## Control Flow
The header contains the key inline normalization rule:
1. `clamp` reduces an element modulo `input_nelts()`, with negative elements interpreted as counting from the end when modular reduction yields a negative remainder.
2. `operator[]` exposes logical permutation elements by applying `clamp` to the possibly compressed underlying encoding.
3. `all_from_input_p` is a convenience wrapper over `all_in_range_p`, translating an input index into the corresponding contiguous element range.
4. The non-inline methods declared here are implemented in `vec-perm-indices.cc`; construction immediately delegates to `new_vector`, so canonicalization is part of object creation.

## Dependencies
- Depends on `int-vector-builder.h` for the encoding container.
- Uses poly-int arithmetic types (`poly_int64`, `poly_uint64`) and GCC IR types `tree` and `rtx` in its conversion API.
- The class is conceptually layered on top of the generic pattern-encoding machinery used elsewhere in vector constants.

## Integration Points
- Front ends and middle-end vector optimizers can treat permutation constants uniformly regardless of whether the source form originated in trees or RTL.
- The encoding object returned by `encoding()` is consumed by tree/RTL vector builders during constant reconstruction.
- The range and series predicates are suitable for target-specific shuffle recognition.

## Risks
- `clamp` relies on `can_div_trunc_p`; if callers pass inconsistent `ninputs` or `nelts_per_input`, all higher-level reasoning becomes invalid.
- The abstraction deliberately exposes encoded data and logical access; consumers that bypass logical access with raw encoding values can mis-handle wrapped permutations.
- The include guard is spelled `GCC_VEC_PERN_INDICES_H`, which is unusual and worth preserving carefully if the file is ever touched.

## Test/Build Signals
- No standalone tests live in this header.
- Its behavior is exercised indirectly by the implementation selftests in `vec-perm-indices.cc`.
- Build compatibility depends on the declared conversions matching tree and RTL vector-builder interfaces.

