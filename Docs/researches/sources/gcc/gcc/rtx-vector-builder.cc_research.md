# Research: sources/gcc/gcc/rtx-vector-builder.cc

## Purpose
`rtx-vector-builder.cc` implements the RTL-facing half of GCC's generic vector constant builder. It finalizes compressed vector descriptions and materializes them as `CONST_VECTOR` RTL nodes, with small fast paths for canonical all-zero/all-one cached constants.

## Important APIs/Data Structures
- `rtx_vector_builder::build(rtvec v)` finalizes the builder and wraps an already-prepared `rtvec` in a `CONST_VECTOR`.
- `rtx_vector_builder::build()` allocates and fills the `rtvec` itself from the builder's element representation.
- `rtx_vector_builder::apply_step(rtx base, unsigned int factor, const poly_wide_int &step)` reconstructs a stepped integer element for compressed patterns.
- `rtx_vector_builder::find_cached_value()` recognizes 1-pattern vectors that match globally cached canonical vector constants.

## Control Flow
- Both `build` overloads start with `finalize()`, inherited from the generic `vector_builder` base, so compression/pattern metadata is settled before emission.
- Each `build` path then calls `find_cached_value`; if a canonical vector constant already exists, it returns that shared node instead of allocating a fresh `CONST_VECTOR`.
- `build(rtvec v)` assumes the element vector is already available, creates a raw `CONST_VECTOR`, and stamps pattern metadata fields `CONST_VECTOR_NPATTERNS` and `CONST_VECTOR_NELTS_PER_PATTERN`.
- `build()` computes element count from `GET_MODE_NUNITS(m_mode)` when constant, otherwise from the encoded representation, allocates an `rtvec`, fills each element through `elt(i)`, and emits the same metadata.
- `find_cached_value()` only considers fully splatted vectors (`encoded_nelts() == 1`). It special-cases `MODE_VECTOR_BOOL` using `const1_rtx`, `constm1_rtx`, and `const0_rtx`, then tries scalar inner-mode `CONST0_RTX`, `CONST1_RTX`, and `CONSTM1_RTX` cache lookups.

## Dependencies
- Includes `rtl.h` and `rtx-vector-builder.h`.
- Depends on the generic base class functionality from `vector-builder.h`, including `finalize`, `encoded_nelts`, `elt`, `npatterns`, and `nelts_per_pattern`.
- Uses RTL constructors/accessors such as `gen_rtx_raw_CONST_VECTOR`, `rtvec_alloc`, `RTVEC_ELT`, `GET_MODE_NUNITS`, `GET_MODE_INNER`, and constant cache macros.
- Uses wide-int utilities through `immed_wide_int_const` and `wi::to_poly_wide`.

## Integration Points
- Vector constant lowering code can use this builder to emit compressed or canonicalized `CONST_VECTOR` nodes without duplicating shape logic.
- `find_cached_value` ties the builder to GCC's global canonical constant caches, reducing duplicate vector RTL nodes for common splats.
- The builder cooperates with the generic `vector_builder` framework but translates its abstract representation into concrete RTL.

## Risks
- Canonical-cache matching only handles `encoded_nelts() == 1`; near-canonical multi-pattern vectors still allocate fresh objects.
- `MODE_VECTOR_BOOL` handling assumes the element is one of exactly three distinguished constants and calls `gcc_unreachable()` otherwise.
- Correctness depends on `finalize()` having already normalized the builder state; changes in the base class protocol could invalidate these assumptions.

## Test/Build Signals
- Compile-time coverage is immediate because template and inline pieces in the header depend on this implementation.
- Runtime correctness would surface in vector constant folding/lowering tests, especially for splats, bool vectors, and poly-int stepped sequences.
