# Research: sources/gcc/gcc/c-family/c-type-mismatch.h

## Purpose
This header defines the reusable diagnostic abstractions for C-family type mismatch reporting. It establishes the label and rich-location types that implementation files can use when describing mismatched operand types.

## Important APIs/Data Structures
- `class range_label_for_type_mismatch : public range_label`
  - Holds `m_labelled_type` and `m_other_type`
  - Declares virtual `get_text(unsigned) const`
- `class maybe_range_label_for_tree_type_mismatch : public range_label`
  - Holds `m_expr` and `m_other_expr`
  - Computes labels lazily from expression trees
- `class binary_op_rich_location : public gcc_rich_location`
  - Constructor takes `op_location_t`, two operand trees, and a `show_types` flag
  - Stores two `maybe_range_label_for_tree_type_mismatch` members
  - Uses private helper `use_operator_loc_p`
- Forward declaration: `class op_location_t`

## Control Flow
- The header itself has no runtime flow, but it defines the contracts that drive later diagnostics:
  - label objects answer `get_text`
  - `binary_op_rich_location` decides whether to attach labels and how many ranges to show

## Dependencies
- `gcc-rich-location.h`
- GCC `tree` type declarations through transitive includes

## Integration Points
- Implemented by `sources/gcc/gcc/c-family/c-type-mismatch.cc`
- Used by C-family diagnostics, especially binary operator warnings that benefit from side-by-side operand highlighting
- The comments explicitly expect each frontend to provide its own `range_label_for_type_mismatch` text-generation behavior

## Risks
- The API is intentionally abstract; if a frontend omits or weakly implements `range_label_for_type_mismatch::get_text`, labels degrade.
- `binary_op_rich_location` depends on `op_location_t` shape and semantic conventions defined elsewhere.

## Test/Build Signals
- Build signal is successful subclassing and linkage of `range_label_for_type_mismatch::get_text`.
- Diagnostic regression tests that assert labeled ranges are the practical verification path.
