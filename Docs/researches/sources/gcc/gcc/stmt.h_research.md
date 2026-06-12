# Research: sources/gcc/gcc/stmt.h

## Purpose
Declares the statement-expansion and asm-constraint APIs implemented in `stmt.cc`.

## Important APIs/Data Structures
- Declares label/RTL helpers: `label_rtx`, `force_label_rtx`, and `jump_target_rtx`.
- Declares asm-related helpers: `parse_output_constraint`, `parse_input_constraint`, `decode_hard_reg_constraint`, `resolve_asm_operand_names`, and conditionally `tree_overlaps_hard_reg_set`.
- Declares statement expanders: `expand_label`, `expand_case`, and `expand_sjlj_dispatch_table`.
- Forward-declares `gimplify_reg_info`.

## Control Flow
This header has no runtime logic. Its “control flow” is API partitioning: callers use it to reach label creation, inline-asm validation/rewriting, and switch expansion routines without depending on the implementation file directly.

## Dependencies
It depends on GCC tree, RTL, and hard-register types being visible from the including context. The `#ifdef HARD_CONST` block deliberately avoids forcing all includers to depend on `hard-reg-set.h`.

## Integration Points
This is the public surface for the subset of `stmt.cc` that other GCC components invoke. It is especially relevant to gimplification, front-end asm handling, and lowering of `GIMPLE_SWITCH`.

## Risks
Because the declarations span both frontend-adjacent and backend-adjacent concepts, misuse by callers without the right surrounding invariants is possible. The conditional declaration for hard-register overlap checks also means include-order and macro environment matter.

## Test/Build Signals
There are no direct tests here. Compile-time integration is the main signal: if callers and `stmt.cc` drift out of sync, this header is where the mismatch becomes visible.
