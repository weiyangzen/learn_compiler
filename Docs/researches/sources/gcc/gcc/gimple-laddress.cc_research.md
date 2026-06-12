# Research: sources/gcc/gcc/gimple-laddress.cc

## Purpose
This file implements the `laddress` GIMPLE pass, which lowers non-invariant `ADDR_EXPR` assignments into explicit base-plus-offset form. The stated goal is to expose common subexpression opportunities and help the vectorizer by making address arithmetic more explicit in SSA.

## Important APIs/data structures
- Pass class `pass_laddress`.
- Main execution routine `pass_laddress::execute`.
- Core helpers it uses from elsewhere:
  - `get_inner_reference`
  - `force_gimple_operand_gsi`
  - `build_fold_addr_expr`
  - `gimple_build_assign`
  - `gsi_replace`
- GCC IR objects involved are simple: `basic_block`, `gimple_stmt_iterator`, `gimple`, and `tree`.

## Control flow
- The pass gates on `optimize != 0`.
- `execute` iterates over all basic blocks and statements.
- For each statement it keeps only assignments where:
  - RHS code is `ADDR_EXPR`
  - the address is not already a GIMPLE-invariant address
- It then decomposes the referenced object with `get_inner_reference`, computes byte offset from bit position, folds byte position into any existing offset, forces the offset and base address into GIMPLE operands, and replaces:
  - `_4 = &b[i_9];`
  with an explicit pointer-plus sequence ending in:
  - `_4 = &b + offset;`
- If there is no dynamic offset, the statement is left as-is.

## Dependencies
- Uses alias/tree-SSA infrastructure, VRP headers, gimplification helpers, and iterator support.
- Depends on generic tree decomposition routines and GIMPLE operand forcing from other middle-end components.

## Integration points
- Registered by `make_pass_laddress`.
- It is a straightforward local transform with no TODO flags, so it relies on the fact that `force_gimple_operand_gsi` and `gsi_replace` preserve necessary invariants.
- Intended downstream consumers are vectorization and generic scalar optimization passes that benefit from explicit pointer arithmetic.

## Risks
- The pass assumes `bitpos` is exactly divisible by `BITS_PER_UNIT`; it uses `exact_div`, so unusual references would fail assertions rather than degrade gracefully.
- Address arithmetic expansion can increase IR size and may expose target-specific pointer arithmetic corner cases.
- It only rewrites when an offset exists; that keeps the pass simple but leaves some address expressions untouched.
- The comment notes expected vectorizer/CSE benefit, but there is no local profitability check.

## Test/build signals
- Requires `PROP_cfg | PROP_ssa` and runs only under optimization.
- No explicit dump logging appears here, so regression evidence would usually come from before/after GIMPLE dumps or from downstream optimization improvements.
- Because the transform is local and uses `gsi_replace`, SSA integrity after the pass is an important indirect correctness signal.
