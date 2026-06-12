# Research: sources/gcc/gcc/gimple-expr.h

## Purpose
This header declares the public utility surface for GIMPLE expression and declaration handling. It is a central contract for passes and gimplification code that need to query legality of trees in GIMPLE form, create temporaries, manipulate function bodies, or reason about type-conversion triviality.

## Important APIs/Data Structures
- Type/conversion API:
  - `useless_type_conversion_p`
  - inline `types_compatible_p`
  - inline `is_gimple_reg_type`
- Function body API:
  - `gimple_set_body`
  - `gimple_body`
  - `gimple_has_body_p`
- Decl/temp API:
  - `gimple_decl_printable_name`
  - `copy_var_decl`
  - `create_tmp_var_name`
  - `create_tmp_var_raw`
  - `create_tmp_var`
  - `create_tmp_reg`
  - `create_tmp_reg_fn`
- Expression decomposition/classification:
  - `extract_ops_from_tree`
  - `gimple_cond_get_ops_from_tree`
  - `canonicalize_cond_expr_cond`
  - `is_gimple_lvalue`, `is_gimple_val`, `is_gimple_reg`, `is_gimple_address`, `is_gimple_call_addr`, `is_gimple_mem_ref_addr`, and related predicates.
- Addressability API:
  - `flush_mark_addressable_queue`
  - `mark_addressable`
- Inline structural predicates:
  - `is_gimple_variable`
  - `is_gimple_id`
  - `virtual_operand_p`
  - `is_gimple_addressable`
  - `is_gimple_constant`
  - `gimple_call_addr_fndecl`

## Control Flow
The header itself is declarative, but it sketches the intended workflow of many middle-end clients:
1. Normalize or inspect tree expressions with `extract_ops_from_tree` and condition helpers.
2. Check whether operands satisfy GIMPLE legality predicates.
3. Create temporaries when expressions need lowering.
4. Mark declarations addressable or attach GIMPLE bodies to functions where needed.

The inline helpers also provide fast-path classification without forcing callers into the heavier implementation file for common checks.

## Dependencies
- Depends on ubiquitous GCC tree and GIMPLE core definitions being available before inclusion.
- Inline helpers use tree-code macros, SSA operand helpers, and declaration predicates defined elsewhere in the GCC middle-end.

## Integration Points
- This is a broad utility header consumed across gimplification, SSA construction, optimization passes, and diagnostics.
- `gimple_call_addr_fndecl` specifically connects generic call operands back to direct `FUNCTION_DECL` knowledge when recoverable.
- The header exposes both high-level APIs and low-level inline predicates, making it performance-sensitive as well as semantically central.

## Risks
- Many predicates in this header define what the middle-end considers legal GIMPLE; misuse or semantic drift can destabilize multiple passes.
- Inline helpers are easy to call and hard to audit globally, so even small changes in classification logic can have large effects.
- Because the declarations are so widely shared, signature changes have a high blast radius across the compiler.

## Test/Build Signals
- Compile-time coverage is strong because this header is widely included.
- Runtime validation should focus on gimplification correctness, SSA legality, temporary creation, call-address recognition, and condition normalization.
- Any mismatch between inline assumptions here and implementation behavior in `gimple-expr.cc` would likely show up as assertion failures or malformed GIMPLE in downstream passes.
