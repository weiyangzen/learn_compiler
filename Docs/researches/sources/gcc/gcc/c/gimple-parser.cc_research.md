# Research: sources/gcc/gcc/c/gimple-parser.cc

## Purpose

`gimple-parser.cc` implements the C front end's parser for functions written in textual GIMPLE form. It accepts bodies attached to `__GIMPLE` declarations, optionally at progressively richer IL levels (`gimple`, `gimple_cfg`, `gimple_ssa`), constructs GIMPLE statements and expressions, and, when requested, also builds CFG edges, loop headers, PHIs, and SSA bookkeeping so the resulting function can enter the middle-end pipeline at a chosen pass boundary.

## Important APIs and Data Structures

- `c_parser_parse_gimple_body(...)`: top-level entry point that initializes function state, parses the body, finalizes either a plain GIMPLE sequence or CFG/SSA form, validates the resulting IL, and dumps it.
- `c_parser_gimple_or_rtl_pass_list(...)`: parses pass-list metadata and IL qualifiers attached to `__GIMPLE` / `__RTL`.
- `class gimple_parser`: lightweight wrapper around `c_parser *` plus CFG construction state.
- `gimple_parser::gimple_parser_edge`: stores deferred CFG edges with `src`, `dest`, `flags`, and `profile_probability`.
- `auto_vec<gimple_parser_edge> edges`: accumulates edges while parsing before the CFG is fully stitched.
- `basic_block current_bb`: tracks the active block for statement placement in CFG modes.

Important helper families:

- Structure and statement parsing: `c_parser_gimple_compound_statement`, `c_parser_gimple_statement`, `c_parser_gimple_declaration`, `c_parser_gimple_label`, `c_parser_gimple_goto_stmt`, `c_parser_gimple_if_stmt`, `c_parser_gimple_switch_stmt`, `c_parser_gimple_try_stmt`, `c_parser_gimple_return_stmt`
- Expression parsing: `c_parser_gimple_binary_expression`, `c_parser_gimple_unary_expression`, `c_parser_gimple_postfix_expression`, `c_parser_gimple_postfix_expression_after_primary`, `c_parser_gimple_expr_list`
- SSA / CFG helpers: `c_parser_gimple_parse_bb_spec`, `c_parser_gimple_parse_bb_spec_edge_probability`, `c_parser_parse_ssa_name_id`, `c_parser_parse_ssa_name`
- Specialized textual IL constructs: `.IFN(...)` internal calls, `__MEM`, `__VIEW_CONVERT`, `__BIT_FIELD_REF`, `_Literal`, `__MIN`, `__MAX`, `__BIT_INSERT`, `__VEC_PERM`

The implementation works directly with GCC tree and gimple builders such as `gimple_build_assign`, `gimple_build_call_from_tree`, `gimple_build_switch`, `gimple_build_try`, `create_phi_node`, `add_phi_arg`, `make_edge`, `update_stmt`, and `update_ssa`.

## Control Flow

`c_parser_parse_gimple_body` drives the file in phases:

1. Construct a `gimple_parser`, initialize a statement list and scope, and record the requested `startwith` pass name in `cfun->pass_startwith`.
2. Initialize Tree SSA infrastructure with `init_tree_ssa`.
3. Branch by requested IL level:
   - `cdil_gimple`: treat the body as structured GIMPLE without CFG yet.
   - `cdil_gimple_cfg` / `cdil_gimple_ssa`: register CFG hooks, create an empty CFG, seed `current_bb` with the entry block, initialize loop scaffolding, and optionally initialize SSA operands.
4. Parse the compound body with `c_parser_gimple_compound_statement`.
5. For plain GIMPLE, synthesize a default `return` if the parsed body lacks one.
6. Pop the frontend scope and bind expression, then either:
   - wrap the parsed sequence in a `gimple_bind` and attach it directly to the function body, or
   - register local declarations, materialize deferred CFG edges, backfill switch edges, compute dominators, convert parsed `IFN_PHI` calls into real PHI nodes, update SSA, and repair loop structure.
7. If CFG exists, install entry counts, recompute hot-block thresholds, and rebuild callgraph edges.
8. Verify the final IL with `verify_gimple_in_cfg` or `verify_gimple_in_seq`; on failure, the function body/CFG is zapped.
9. Dump the function at `TDI_gimple`.

Within that entry point, `c_parser_gimple_compound_statement` performs most syntactic dispatch:

- It requires `{...}`, consumes initial local declarations, then repeatedly classifies tokens as try/if/switch/goto/return/label/basic-block marker/empty statement/general expression statement.
- In CFG modes, `__BB(index, ...) :` starts a new explicit basic block, flushes pending statements into the previous block, allocates and links the new block, records optional loop-header metadata and block counts, and updates `current_bb`.
- On closing brace, any remaining pending sequence is inserted into the active block.

Statement parsing is intentionally GIMPLE-specific:

- `c_parser_gimple_statement` handles assignment-like statements, no-LHS calls, calls with LHS, PHI syntax encoded temporarily as internal calls, casts, unary ops, binary ops, and ternary conditional assignments.
- `c_parser_gimple_if_stmt` only accepts goto-based branches; in CFG modes it records true/false successor edges, otherwise it resolves frontend labels.
- `c_parser_gimple_switch_stmt` builds a `gswitch` from textual `case`/`default` clauses and later relies on the top-level CFG finalization to add missing case edges.
- `c_parser_gimple_try_stmt` only supports `try/finally` and optional `else`; `catch` is explicitly rejected.
- `c_parser_gimple_return_stmt` validates return typing through `c_finish_gimple_return` before building `greturn`.

Expression parsing is split roughly by precedence but deliberately narrower than full C:

- Unary parsing rejects logical `!` and maps textual helpers like `__ABS`, `__ABSU`, `__MIN`, `__MAX`, `__VEC_PERM`, and `__BIT_INSERT` to tree codes.
- Binary parsing recognizes a fixed set of valid GIMPLE operators and special identifiers like `__MULT_HIGHPART` and `__ROTATE_LEFT`; `&&` and `||` are explicitly invalid.
- Postfix parsing resolves constants, strings, internal function calls, special memory/view nodes, `_Literal`, SSA names, ordinary identifiers, subscripting, calls, field access, and pointer-field access.
- SSA names are recognized textually via trailing `_N` versions, or anonymous `_N` declarations in local declarations for register-like types.

## Dependencies

This file depends on a broad slice of GCC frontend and middle-end infrastructure:

- C frontend parsing and semantics: `c-parser.h`, `c-tree.h`, `c-lang.h`, `c-family/*`, `attribs.h`, `stor-layout.h`, `builtins.h`
- Tree/GIMPLE/SSA/CFG internals: `tree.h`, `gimple.h`, `basic-block.h`, `cfg.h`, `tree-ssa.h`, `gimple-iterator.h`, `tree-into-ssa.h`, `tree-cfg.h`, `tree-phinodes.h`, `tree-dfa.h`
- Pass, callgraph, and profiling support: `tree-pass.h`, `pass_manager.h`, `cgraph.h`, `profile_count`, `profile_probability`
- Diagnostics and utility infrastructure: `gcc-rich-location.h`, `stringpool.h`, `context.h`, `bitmap.h`

The parser is tightly coupled to global current-function state such as `cfun`, `current_function_decl`, `num_ssa_names`, loop tables, and entry/exit blocks.

## Integration Points

- Integrated into the C parser as the implementation behind `__GIMPLE` function bodies and `__GIMPLE(...)` / `__RTL(...)` declaration annotations.
- Uses middle-end builders directly so parsed textual IL can be inserted into GCC's normal function representation without a separate translation layer.
- Rebuilds CFG, dominators, loop metadata, callgraph edges, and SSA state so downstream passes can start from the user-specified IL level and `startwith` pass.
- The pass-list parser writes into `c_declspecs`, making it part of declaration-specifier parsing rather than a post-pass annotation.
- Validation hooks (`verify_gimple_in_cfg`, `verify_gimple_in_seq`) ensure malformed textual IL is rejected before later passes consume it.

## Risks

- The grammar is intentionally partial compared with full GIMPLE dumps. Unsupported constructs, especially exception handling beyond `try/finally`, will fail hard.
- CFG/SSA modes are sensitive to textual correctness: block ids, loop headers, PHI source edges, and SSA definitions must line up exactly or the parser emits diagnostics or later verification fails.
- Several textual constructs encode nontrivial IR nodes directly (`__MEM`, `_Literal`, internal fns, target mem refs), so malformed operands can build semantically inconsistent trees if validation coverage misses a case.
- The implementation relies heavily on ambient globals (`cfun`, current bindings, SSA tables), which makes reentrancy and partial parsing difficult.
- SSA-name declaration handling is explicitly simplistic for pointer forms and anonymous names, and comments note known limitations around named SSA names in dumps.
- Some recovery paths call `c_parser_skip_until_found` and continue, so parse errors can cascade into partially built IR until the final verifier zaps the body.

## Test/Build Signals

- Frontend tests that parse `__GIMPLE` functions at `gimple`, `cfg`, and `ssa` levels are the clearest behavioral signal.
- Verification is built in: successful parses must pass `verify_gimple_in_cfg` or `verify_gimple_in_seq`; failures intentionally clear the body/CFG.
- SSA mode specifically depends on PHI conversion, SSA-name gap filling, virtual SSA update, and loop fixup, so tests covering textual PHIs and explicit block graphs are important.
- The parser emits structured diagnostics for invalid operators, missing block specs, invalid loop headers, undeclared SSA names, and bad return typing; negative tests can assert those messages or at least the failure mode.
- Because the function ends with `dump_function(TDI_gimple, ...)`, dump-based tests are a natural fit for checking normalized output after parsing.
