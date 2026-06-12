# Research: sources/gcc/gcc/c-family/c-type-mismatch.cc

## Purpose
This implementation file provides shared diagnostic helpers for reporting C-family type mismatches with richer source ranges. Its main job is to convert trees and operator locations into `gcc_rich_location` objects with optional per-operand type labels.

## Important APIs/Data Structures
- `maybe_range_label_for_tree_type_mismatch::get_text(unsigned)`: derives a label from an expression’s `TREE_TYPE`, optionally contrasting it with another expression’s type.
- `binary_op_rich_location::binary_op_rich_location(const op_location_t&, tree, tree, bool)`: builds either a three-range or one-range diagnostic location for binary operators.
- `binary_op_rich_location::use_operator_loc_p(...)`: decides whether enough location fidelity exists to split the operator and both operands into separate highlighted ranges.
- Uses:
  - `range_label_for_type_mismatch`
  - `gcc_rich_location`
  - `highlight_colors::lhs` / `highlight_colors::rhs`

## Control Flow
- `get_text` rejects null or non-expression trees, otherwise extracts `TREE_TYPE` from both expressions and delegates formatting to `range_label_for_type_mismatch`.
- `binary_op_rich_location` defaults to the combined operator location, then upgrades to a richer three-part view when operator and operand locations are all usable.
- `use_operator_loc_p` prefers the operator location when the combined location is missing, rejects it when the operator location is missing, and otherwise requires locations on both operands.

## Dependencies
- Diagnostic infrastructure: `diagnostic.h`, `diagnostic-core.h`, `gcc-rich-location.h`, `diagnostic-highlight-colors.h`
- GCC tree and input machinery: `tree.h`, `tree-core.h`, `input.h`
- Public declarations from `sources/gcc/gcc/c-family/c-type-mismatch.h`

## Integration Points
- Shared by warning and error code that wants richer binary-operator diagnostics, including code in `c-warn.cc`.
- Relies on front-end-specific implementations of `range_label_for_type_mismatch::get_text`, as noted in the header comments.

## Risks
- Diagnostic quality depends on location fidelity already attached to trees; poor locations collapse the richer output to a combined range.
- The implementation assumes callers pass real expressions when asking for type labels.
- Because labeling is delegated, inconsistencies across front ends are possible.

## Test/Build Signals
- Build signal is successful compilation against GCC diagnostic and tree APIs.
- Useful runtime signals are diagnostic tests that compare caret/range output for binary operator type mismatches and tautological comparisons.
