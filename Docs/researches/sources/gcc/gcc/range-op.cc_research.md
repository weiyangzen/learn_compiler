# Research: sources/gcc/gcc/range-op.cc

## Purpose
`range-op.cc` is the implementation core for GCC's range-operator framework. It binds tree/gimple operator codes to `range_operator` implementations, dispatches operations across integer, floating, and pointer range classes, and provides default algorithms for folding result ranges, back-solving operand ranges, propagating relations, and updating known bitmasks. In practice this file is a central execution engine for value range propagation over expressions.

## Important APIs/Data Structures
- `range_op_table operator_table`: process-global table that maps tree codes and a few synthetic opcodes to operator singletons.
- Static operator instances such as `op_equal`, `op_plus`, `op_cast`, `op_bitwise_and`, etc.: concrete `range_operator` implementations registered into the table at startup.
- `range_op_handler`: lightweight dispatcher that wraps one operator pointer and exposes `fold_range`, `op1_range`, `op2_range`, relation queries, `overflow_free_p`, and `operand_check_p`.
- `dispatch_trio` plus `RO_III`, `RO_FFF`, `RO_PPP`, etc.: compact encoding of the output and operand range discriminators (`VR_IRANGE`, `VR_FRANGE`, `VR_PRANGE`) used to choose the correct overload.
- `update_known_bitmask`: helper that derives output bit knowledge from operand bitmasks using `bit_value_unop` / `bit_value_binop`.
- `get_shift_range`, `max_limit`, `min_limit`, `value_range_from_overflowed_bounds`: local helpers supporting operator implementations elsewhere in the file.
- Default `range_operator` methods:
  - `wi_fold`, `wi_fold_in_parts`, `wi_fold_in_parts_equiv`
  - `fold_range` for integer ranges
  - default `op1_range`, `op2_range`, relation methods, `update_bitmask`, `overflow_free_p`, `operand_check_p`

## Control Flow
- Static initialization constructs `operator_table`; its constructor calls `initialize_integral_ops`, `initialize_pointer_ops`, and `initialize_float_ops`, then installs generic operators for tree codes like comparisons, casts, arithmetic, and bitwise ops.
- `range_op_handler(unsigned code)` resolves an opcode to either a registered operator or the `default_operator`.
- Each public handler method computes a discriminator triple from runtime range classes and switches on it:
  - `fold_range` dispatches to the matching typed `range_operator::fold_range`.
  - `op1_range` and `op2_range` back-propagate a result range into one operand when supported.
  - relation methods (`lhs_op1_relation`, `lhs_op2_relation`, `op1_op2_relation`) query symbolic relations only for supported type combinations.
- The default integer `range_operator::fold_range` performs the main algorithm:
  - fast-return on empty/undefined/varying cases via `empty_range_varying`
  - if operands are known equivalent and equal, fold matching subranges only
  - if both are single-pair ranges or cross product would explode, summarize directly
  - otherwise compute a subrange cross product, union intermediate results, and bail out early once varying
  - after folding, apply relation-based refinement and bitmask updates
- `wi_fold_in_parts` and `_equiv` increase precision by enumerating very small subranges instead of immediately summarizing.
- Unsupported type combinations typically return `false` or `VREL_VARYING`; checking builds assert operand compatibility before dispatch.

## Dependencies
- GCC middle-end IR/type infrastructure: `tree.h`, `gimple.h`, `ssa.h`, `fold-const.h`, `gimple-fold.h`, `tree-cfg.h`, `wide-int.h`.
- Value-range and relation machinery: `value-relation.h`, `range-op.h`, `range-op-mixed.h`, `tree-ssa-ccp.h`.
- Pointer/integer/float range classes and helpers are assumed from headers included transitively through `range-op.h` and related range headers.
- Bitmask reasoning depends on `bit_value_unop`, `bit_value_binop`, and `irange_bitmask`.

## Integration Points
- Consumers in GCC VRP/ranger code can instantiate `range_op_handler(code)` for a tree/gimple opcode and use it uniformly without caring about the underlying operator class.
- `range_cast` in `range-op.h` relies on `CONVERT_EXPR` support implemented through this table and dispatch path.
- The operator table leaves room for synthetic opcodes such as `OP_WIDEN_MULT_SIGNED`, which lets other range code use non-tree operations through the same interface.
- `update_known_bitmask` feeds richer information back into result ranges, helping later optimization passes and relation reasoning.

## Risks
- The translation unit is large and highly centralized; behavioral changes can affect many operators at once.
- Precision/performance tradeoffs are explicit. The file caps cross-product work (`num_lh * num_rh > 12`, subrange count thresholds) to avoid exponential blowups, but those heuristics can reduce precision.
- Unsupported discriminator combinations silently return conservative defaults in some paths; callers must cope with `false`/`VREL_VARYING`.
- Bitmask propagation is skipped for undefined/singleton cases and relies on correct type/sign handling. A mismatch here could produce unsound known-bit facts.
- Static global initialization order is local to this TU; adding new operators requires correct registration in `range_op_table`.

## Test/Build Signals
- No file-local tests are present here.
- The file includes many `gcc_checking_assert` / `gcc_assert` guards, so checking builds are an important signal for dispatch and type-contract violations.
- The code is wired into GCC's VRP/ranger functionality, so regressions are likely to surface through optimization regression tests rather than unit tests.
- Build-time signals include successful compilation against GCC internals and successful linkage of the static operator singletons and initialization hooks.
