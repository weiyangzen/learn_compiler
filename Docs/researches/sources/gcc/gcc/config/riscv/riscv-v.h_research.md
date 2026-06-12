# Research: sources/gcc/gcc/config/riscv/riscv-v.h

## Purpose

`riscv-v.h` is the lightweight interface header for RVV helper code implemented in `riscv-v.cc`. Its main role is to expose:
- RVV mode-query helpers
- the `rvv_builder` class used to analyze and assemble constant vector patterns
- a predicate for vector immediate legality

The header keeps the public RVV helper surface small while allowing other RISC-V backend files to reuse the builder logic without seeing the entire implementation body.

## Important APIs and data structures

### `get_mask_mode (machine_mode)`

Returns the appropriate RVV mask mode for a data mode. This is important because RVV mask modes are not a direct 1:1 textual transformation of the source mode, especially when tuple modes are involved.

### `get_vector_mode (scalar_mode, poly_uint64)`

Looks up a legal RVV machine mode for a scalar element mode plus element count. It returns `opt_machine_mode`, signaling that the requested combination may not exist.

### `class rvv_builder : public rtx_vector_builder`

This is the central data structure in the header.

Constructor behavior:
- stores the source vector inner mode and its bit/byte size
- derives the mask mode via `get_mask_mode`
- derives an integer scalar mode for the element width
- derives the corresponding integer vector mode through `get_vector_mode (...).require ()`

Public analysis and transformation methods:
- `can_duplicate_repeating_sequence_p`
- `is_repeating_sequence`
- `get_merged_repeating_sequence`
- `repeating_sequence_use_merge_profitable_p`
- `combine_sequence_use_slideup_profitable_p`
- `combine_sequence_use_merge_profitable_p`
- `get_merge_scalar_mask`
- `single_step_npatterns_p`
- `npatterns_all_equal_p`
- `interleaved_stepped_npatterns_p`
- `npatterns_vid_diff_repeated_p`

Public accessors expose derived state:
- `new_mode`
- `inner_mode`
- `inner_int_mode`
- `mask_mode`
- `int_mode`
- `inner_bits_size`
- `inner_bytes_size`

Private stored fields:
- `m_inner_mode`
- `m_inner_int_mode`
- `m_new_mode`
- `m_new_inner_mode`
- `m_mask_mode`
- `m_int_mode`
- `m_inner_bits_size`
- `m_inner_bytes_size`

### `valid_vec_immediate_p (rtx)`

Advertises whether a vector constant is legal for immediate-style RVV handling. The implementation lives in `riscv-v.cc`.

## Control flow

The header itself contains almost no runtime control flow, but its constructor embeds important initialization flow for `rvv_builder`:
1. Initialize the base `rtx_vector_builder`.
2. Cache the vector's inner scalar mode and scalar size metadata.
3. Compute the related mask mode.
4. Resolve a scalar integer mode matching the inner element width and assert that it exists.
5. Resolve a corresponding integer vector mode with the same element count and require that it exists.

That setup means subsequent builder methods can reason about masks, arithmetic, and merge patterns without recalculating mode relationships.

## Dependencies

- Includes `rtx-vector-builder.h`, so the class is directly layered on GCC's generic vector-builder utility.
- Uses `machine_mode`, `scalar_mode`, `scalar_int_mode`, `opt_machine_mode`, and `poly_uint64` from GCC core/backend type systems.
- Depends on `get_mask_mode` and `get_vector_mode`, both implemented in `riscv-v.cc`.
- Uses `int_mode_for_size (...).exists (...)` and `GET_MODE_*` macros inside the constructor, so it assumes GCC target mode tables are already available.

## Integration points

- Other RISC-V backend files can include this header to analyze constant vector patterns without reimplementing RVV-specific mode reasoning.
- `riscv.cc` is one visible consumer from repository-wide symbol search.
- The builder's methods are implemented in `riscv-v.cc`, so this header is tightly coupled to that implementation unit rather than being a generic standalone abstraction.
- `valid_vec_immediate_p` is also consumed outside this header, notably in the main RISC-V backend.

## Risks

- The constructor uses `.require ()` for vector-mode lookup and `gcc_assert` for integer-mode resolution, so invalid mode combinations fail hard rather than degrading gracefully.
- `using namespace riscv_vector;` appears before reopening the namespace, which broadens namespace injection in includers more than a minimal header normally would.
- `new_mode` and `m_new_inner_mode` are not initialized by the constructor itself; they are intended to be set by later builder analysis paths. Misuse before classification could expose partially prepared state.
- Because `rvv_builder` inherits from generic `rtx_vector_builder` while adding RVV-specific invariants, callers must respect those invariants or they may hit backend assertions in the implementation.

## Test/build signals

- The header is included by `riscv-v.cc` and is also referenced from `riscv.cc` according to repository symbol search, so breakage would likely surface during normal RISC-V backend compilation.
- ChangeLog entries mention moving `rvv_builder` into this header and later expanding helpers, which suggests this interface is maintained as a stable reuse point.
- Useful validation signals after edits would be:
  - successful compilation of `riscv-v.cc` and `riscv.cc`
  - no constructor assertion failures when materializing RVV constant vectors
  - regression coverage for vector immediate legality and builder-driven constant synthesis
