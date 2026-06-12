# Research: sources/gcc/gcc/vector-builder.h

## Purpose
`vector-builder.h` defines a generic compression and canonicalization engine for vector constants. Rather than storing every vector element explicitly, it represents vectors as interleaved patterns with up to three encoded elements per pattern and lets derived builders decide equality, step semantics, and element elision rules.

## Important APIs/Data Structures
- `template<typename T, typename Shape, typename Derived> class vector_builder`
  - Metadata: `m_full_nelts`, `m_npatterns`, `m_nelts_per_pattern`
  - Base storage: inherits from `auto_vec<T, 32>`
- Shape/query APIs:
  - `full_nelts`, `npatterns`, `nelts_per_pattern`, `encoded_nelts`, `encoded_full_vector_p`, `elt`
- Build/setup APIs:
  - `new_vector`
  - `new_unary_operation`
  - `new_binary_operation`
  - `binary_encoded_nelts`
  - `finalize`
- Internal canonicalization helpers:
  - `count_dups`
  - `reshape`
  - `repeating_sequence_p`
  - `stepped_sequence_p`
  - `try_npatterns`

## Control Flow
1. A derived builder starts with `new_vector` or the unary/binary setup helpers, which establish shape, pattern count, and elements-per-pattern while reserving backing storage.
2. Callers then populate the explicit encoded elements through the inherited vector interface.
3. `elt` reconstructs logical vector elements. If the requested index is not explicitly stored, it identifies the pattern and extrapolates from the last encoded values, optionally applying an arithmetic step.
4. `finalize` canonicalizes the encoding:
   - verifies equal distribution of elements across patterns,
   - trims over-encoded constant-length vectors back to one explicit element per output lane when possible,
   - reduces 3-element patterns to 2 or 1 when repeated tails show that steps or background values are redundant,
   - searches for a smaller number of patterns, either by repeated halving for power-of-two pattern counts or by divisor search otherwise.
5. `try_npatterns` is the core reduction primitive, validating whether a candidate smaller pattern count can preserve semantics with 1-, 2-, or 3-element encodings.

## Dependencies
- Depends on `auto_vec` from `vec.h` and poly-int arithmetic (`poly_uint64`).
- The derived type must supply semantic hooks such as `equal_p`, `allow_steps_p`, `integral_p`, `step`, `apply_step`, `can_elide_p`, `note_representative`, and several static shape/query functions.
- Used conceptually by builder specializations for tree and RTL vector constants.

## Integration Points
- `vec-perm-indices.cc` relies on the same style of pattern encoding and canonicalization when manipulating permutation vectors.
- Tree and RTL constant builders can instantiate this template to share compression logic while customizing element semantics.
- Binary operations can use `binary_encoded_nelts` even when the final result is not itself a constant vector, which makes this class useful as both builder and planning utility.

## Risks
- The contract between `vector_builder` and `Derived` is large and informal. A derived class that implements `step`, `can_elide_p`, or `note_representative` incorrectly can silently miscanonicalize vectors.
- `finalize` has several nontrivial canonicalization paths, especially for power-of-two patterns and wrapped stepped sequences. Regressions here would affect vector-constant equality and target shuffle recognition.
- Variable-length vectors are handled conservatively in unary/binary setup: when stepped encodings are disallowed and the length is not constant, the operation simply fails.

## Test/Build Signals
- No selftests are defined in this header.
- Its main build signal is successful instantiation by downstream builder specializations and the correctness of files that depend on compressed vector constants, notably `vec-perm-indices.cc`.
- The header uses `gcc_assert`/`gcc_checking_assert` to enforce structural invariants during checking builds.

