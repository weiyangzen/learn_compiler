# Research: sources/gcc/gcc/tree-phinodes.h

## Purpose

`tree-phinodes.h` declares the public PHI-node manipulation helpers used by GCC’s SSA and CFG transformation code and provides a pair of inline utilities for mapping PHI operand uses back to argument indices and incoming edges.

## Important APIs and Data Structures

- Public PHI lifecycle/manipulation declarations:
  - `phinodes_print_statistics`
  - `reserve_phi_args_for_new_edge`
  - `create_phi_node`
  - `add_phi_arg`
  - `remove_phi_args`
  - `remove_phi_node`
  - `remove_phi_nodes`
  - `degenerate_phi_result`
  - `set_phi_nodes`
- Inline operand helpers:
  - `gimple_phi_arg_imm_use_ptr(gimple *, int)`
  - `gimple_phi_arg_imm_use_ptr_from_edge(gimple *, const_edge)`
  - `phi_arg_index_from_use(use_operand_p)`
  - `phi_arg_edge_from_use(use_operand_p)`
- Core dependent data structures visible through declarations:
  - `gphi`
  - `basic_block`
  - `edge`
  - `gimple_stmt_iterator`
  - `gimple_seq`
  - `use_operand_p`
  - `struct phi_arg_d`

## Control Flow

- Most behavior is implemented in `tree-phinodes.cc`; this header exposes those routines to callers.
- The inline helpers provide fast structural navigation:
  - `gimple_phi_arg_imm_use_ptr` returns the immediate-use cell for the `i`th PHI argument.
  - `gimple_phi_arg_imm_use_ptr_from_edge` resolves the immediate-use cell for the argument associated with a specific incoming edge.
  - `phi_arg_index_from_use` recovers the PHI argument index from a raw use pointer by pointer arithmetic against the PHI’s argument array.
  - `phi_arg_edge_from_use` maps that recovered index back to the incoming CFG edge.

## Dependencies

- Requires the surrounding GCC IR headers to provide definitions for GIMPLE, SSA operands, CFG edges, and PHI argument accessors/macros.
- Uses inline assertions such as `gcc_checking_assert`, so it depends on GCC’s checking/debug infrastructure being available in including translation units.

## Integration Points

- Used by any pass that edits CFG predecessor lists or updates SSA PHIs after transformations.
- The inline use-to-index and use-to-edge conversions integrate PHI operand storage with GCC’s generic immediate-use system, allowing clients that only have a `use_operand_p` to recover CFG context.
- `tree-parloops.cc` and many loop/SSA passes indirectly depend on these declarations when they create or update PHIs during structural rewrites.

## Risks

- `phi_arg_index_from_use` depends on layout assumptions: `imm_use` must remain the first field in `phi_arg_d`, and the pointer arithmetic must stay aligned with `gimple_phi_capacity`. The header includes assertions, but the technique is inherently layout-sensitive.
- Because these helpers are inline and low-level, misuse can propagate subtle SSA corruption across many passes rather than failing locally.
- The header assumes callers honor CFG/PHI invariants, such as edge destination matching the PHI’s basic block.

## Test/Build Signals

- Build failures are likely if any of the dependent PHI accessor macros, operand types, or `phi_arg_d` layout change incompatibly with these inlines.
- Debug builds gain explicit checking through `gcc_checking_assert` in `gimple_phi_arg_imm_use_ptr_from_edge` and `phi_arg_index_from_use`.
- Runtime confidence comes from SSA verification and CFG-editing passes that exercise the declared mutation APIs and the inline use-to-edge/index helpers.
