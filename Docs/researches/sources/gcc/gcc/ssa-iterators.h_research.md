# Research: sources/gcc/gcc/ssa-iterators.h

## Purpose
Defines the inline iterator framework for traversing SSA uses, defs, PHI arguments, and immediate-use chains in GCC’s SSA form.

## Important APIs/Data Structures
- `imm_use_iterator` tracks state for fast and safe immediate-use traversals.
- `ssa_op_iter` plus `ssa_op_iter_type` drive generic operand iteration over statements and PHIs.
- Macro front ends include `FOR_EACH_IMM_USE_FAST`, `FOR_EACH_IMM_USE_STMT`, `FOR_EACH_IMM_USE_ON_STMT`, `FOR_EACH_SSA_*_OPERAND`, and `FOR_EACH_PHI_*`.
- Core helpers manage list linkage (`delink_imm_use`, `link_imm_use`, `relink_imm_use`), read-only traversal, operand iteration, and stmt-grouped use traversal.

## Control Flow
There are two major control-flow families. Immediate-use iteration walks the circular per-SSA-name list anchored in `SSA_NAME_IMM_USE_NODE`; the fast form forbids mutation, while the safe stmt-oriented form first relinks all uses on the same statement into a contiguous sublist so edits can be localized safely. Operand iteration uses `op_iter_init*` to configure an `ssa_op_iter` based on flags such as `SSA_OP_USE`, `SSA_OP_DEF`, `SSA_OP_VUSE`, and `SSA_OP_VDEF`, then advances with `op_iter_next_use`, `op_iter_next_def`, or `op_iter_next_tree`. PHI nodes have separate initialization paths because their operand layout differs from ordinary GIMPLE statements.

## Dependencies
Assumes GCC SSA/GIMPLE infrastructure: `tree`, `gimple`, `gphi`, `ssa_use_operand_t`, operand accessors like `gimple_use_ops`, and SSA-name bookkeeping fields such as `fast_iteration_depth` and `active_iterated_stmt`.

## Integration Points
This header is one of the core glue layers for SSA-based optimization passes. It lets passes query use counts, find single uses, rewrite operands with automatic immediate-use maintenance, and traverse PHI and non-PHI operands through a uniform interface.

## Risks
The mutation rules are subtle. Using the fast iterator while modifying statements or use links will corrupt traversal assumptions, and the safe iterator relies on new uses being inserted at list heads. Because nearly everything is inline and macro-driven, misuse can be hard to debug and may only surface under checking builds.

## Test/Build Signals
There are no embedded selftests in the header. Safety relies on numerous `gcc_checking_assert` guards, especially around iterator nesting and mutation discipline, and on wide downstream exercise by SSA optimization passes.
