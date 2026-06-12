# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/coalesce-1.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises SSA coalescing and copy-coloring behavior. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `VEC_edge_must_be_pointer_type`, `VEC_edge_base_index`, `single_succ_edge`, `gimple_ops`, `gimple_op`, `gimple_phi_arg`, `gimple_switch_label`, `get_use_from_ptr`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `VEC_edge_must_be_pointer_type`, `VEC_edge_base_index`, `single_succ_edge`, `gimple_ops`, `gimple_op`, `gimple_phi_arg`, `gimple_switch_label`, `get_use_from_ptr`, `gimple_phi_arg_imm_use_ptr`, `gather_default_values`, `process_switch`.
- Declared types or aggregate carriers: `gimple_seq_d`, `edge_def`, `basic_block_def`, `tree_exp`, `ssa_use_operand_d`, `phi_arg_d`, `function`, `VEC_edge_base`, `VEC_edge_none`, `VEC_edge_gc`, `gimple_seq_node_d`, `gimple_statement_phi`.
- File-scope state used to anchor optimization effects: `tree_node`, `gimple_statement_d`, `gimple_seq_d`, `edge_def`, `basic_block_def`, `cfun`, `VEC_edge_base`, `gimple_seq_node_d`, `gimple_ops_offset_`, `info`.
- External declarations supplied by the harness/runtime: `label_to_block_fn`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `VEC_edge_must_be_pointer_type`: performs straight-line computation to expose a specific optimization pattern.
- `VEC_edge_base_index`: returns a computed value.
- `single_succ_edge`: calls `VEC_edge_base_index`; returns a computed value.
- `gimple_ops`: calls `gimple_statement_structure`; returns a computed value.
- `gimple_op`: calls `gimple_ops`; returns a computed value.
- `gimple_phi_arg`: returns a computed value.
- `gimple_switch_label`: calls `gimple_op`; returns a computed value.
- `get_use_from_ptr`: returns a computed value.
- `gimple_phi_arg_imm_use_ptr`: calls `gimple_phi_arg`; returns a computed value.
- `gather_default_values`: branches on conditional tests; iterates with explicit loops; calls `label_to_block_fn`, `find_edge`, `single_succ_edge`, `gsi_start_phis`, `gsi_gsi_start_phis`; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `process_switch`: calls `gimple_switch_num_labels`, `gather_default_values`, `gimple_switch_label`.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2 -fdump-rtl-expand-details`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It relies on the optimizer pipeline without pinning the result to a named tree-dump pass.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2 -fdump-rtl-expand-details`.
- Final assertions:
- `scan-rtl-dump-not "partition copy" "expand"`
