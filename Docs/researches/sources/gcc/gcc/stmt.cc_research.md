# Research: sources/gcc/gcc/stmt.cc

## Purpose
Expands statement-level GCC tree/GIMPLE constructs into RTL, with the listed source showing four main responsibilities: label materialization, extended-asm constraint parsing, named-operand resolution, and switch/SJLJ dispatch expansion.

## Important APIs/Data Structures
- Label helpers: `label_rtx`, `force_label_rtx`, `jump_target_rtx`, `emit_jump`, and `expand_label`.
- Extended-asm helpers: `decode_hard_reg_constraint`, `parse_output_constraint`, `parse_input_constraint`, `tree_overlaps_hard_reg_set`, `check_unique_operand_names`, and `resolve_asm_operand_names`.
- Switch helpers: `simple_case_node`, `emit_case_dispatch_table`, `expand_case`, and `expand_sjlj_dispatch_table`.
- Probability helpers: `get_outgoing_edge_probs` and `conditional_probability`.

## Control Flow
Label handling lazily creates `CODE_LABEL` RTL nodes and marks preserved/nonlocal labels as needed. Constraint parsing walks each character of asm constraints, canonicalizes output constraints, validates matching operands, hard-register usage, early-clobber interactions, and target support, and reports user-facing errors for invalid combinations. Named-operand resolution first checks uniqueness, then rewrites `%[name]` and matching-constraint references into numeric operands in both template strings and input constraints. Switch expansion computes case bounds, optionally narrows the index type, builds a `simple_case_node` vector, adjusts default-edge probabilities, and emits either `casesi`/`tablejump`-based dispatch tables or a decrement chain for SJLJ dispatch when tables are not worthwhile.

## Dependencies
This file is deeply tied to GCC backend infrastructure: RTL emission, target hooks, tree/GIMPLE inspection, CFG edges, profile probabilities, optabs, builtins, and asm-constraint decoding support.

## Integration Points
It sits on the front-end/back-end boundary. Front ends and gimplification produce labels, asm expressions, and switches; this file turns them into target-aware RTL sequences that later CFG and machine passes consume. `stmt.h` exposes the most reusable entry points to the rest of GCC.

## Risks
This is low-level, policy-heavy code. Constraint parsing is full of target- and ABI-sensitive corner cases, and incorrect acceptance or rejection of hard-register constraints could produce miscompilations or bad diagnostics. Switch lowering also mutates edge probabilities and can intentionally drop unreachable default edges, so CFG assumptions must stay synchronized with `cfgexpand` and later cleanup passes.

## Test/Build Signals
There are no local selftests in the listed file. The best signals are successful bootstrap/regression coverage of inline asm diagnostics, label handling, and switch lowering across many targets; assertions also protect impossible states such as constant-folded switches reaching this phase.
