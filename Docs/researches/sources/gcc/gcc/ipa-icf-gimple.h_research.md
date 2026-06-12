# Research: sources/gcc/gcc/ipa-icf-gimple.h

## Purpose

`ipa-icf-gimple.h` declares the GIMPLE semantic-comparison interface used by GCC's interprocedural identical code folding pass. It provides the public shape of the `func_checker` engine that decides whether two functions are equivalent after abstracting over SSA numbering and some declaration identity details.

## Important APIs and Data Structures

- Logging helpers and macros:
  - `return_false_with_message_1(...)`
  - `return_false_with_msg(...)`
  - `return_false()`
  - `return_with_result(...)`
  - `return_with_debug(...)`
  - `return_different_stmts_1(...)`
  - `return_different_stmts(...)`
- Namespace `ipa_icf_gimple`
- `sem_bb`: lightweight wrapper for a `basic_block` plus:
  - `nondbg_stmt_count`
  - `edge_count`
- `func_checker : ao_compare`: main comparison class.

`func_checker` exposes:

- constructors and destructor,
- `parse_labels(...)`
- `compare_bb(...)`
- `compare_ssa_name(...)`
- `compare_edge(...)`
- statement comparators for call/assign/cond/label/switch/return/goto/resx/asm,
- declaration/type helpers:
  - `compare_decl(...)`
  - `compare_function_decl(...)`
  - `compare_variable_decl(...)`
  - `compare_loops(...)`
  - `compatible_polymorphic_types_p(...)`
  - `compatible_types_p(...)`
- operand classification and comparison:
  - `operand_access_type { OP_MEMORY, OP_NORMAL }`
  - `operand_access_type_map`
  - `safe_for_total_scalarization_p(...)`
  - `compare_operand(...)`
  - `compare_asm_inputs_outputs(...)`
  - `classify_operands(...)`
  - `get_operand_access_type(...)`
- overrides inherited from `ao_compare`:
  - `operand_equal_p(...)`
  - `hash_operand(...)`

Important private members define the matching state:

- SSA-name bijection vectors for source and target functions,
- source and target function decls,
- optional ignored symbol-node sets,
- source-to-target edge map,
- declaration map,
- label-to-basic-block map,
- flags for label ignoring and TBAA sensitivity,
- cached total-scalarization limit.

## Control Flow

The header outlines a comparison pipeline with three layers:

1. Preprocessing and mapping:
   - construct a `func_checker`,
   - parse labels,
   - establish declaration/edge/SSA maps incrementally.
2. Block and statement comparison:
   - `compare_bb(...)` walks matching blocks,
   - statement-specific routines enforce semantic equivalence.
3. Operand and memory comparison:
   - classify operands as memory or normal,
   - dispatch to alias-object comparison or structural operand comparison,
   - accumulate hash values through `ao_compare` hooks.

The inheritance from `ao_compare` is the key control-flow contract: `func_checker` is both a semantic comparator and a custom hashing/equality provider for tree operands and memory references.

## Dependencies

The header relies on GCC IR and alias-analysis types without including the full implementation:

- `gimple`, `gcall`, `glabel`, `gswitch`, `greturn`, `gresx`, `gasm`
- `basic_block`, `edge`
- `tree`, `const_tree`
- `symtab_node`
- `hash_map`, `hash_set`, `vec`
- `ao_compare`, `inchash::hash`

That dependency set places the header at the seam between GIMPLE, callgraph, and alias/object-reference comparison logic.

## Integration Points

- ICF pass code instantiates `func_checker` to compare function pairs.
- Alias/object-reference comparison code is integrated through the `ao_compare` base class and the overridden hash/equality hooks.
- Optional ignored-node sets allow callers to relax equivalence around selected symbol-table nodes.
- The `m_tbaa` flag lets the caller decide whether type-based alias information participates in equivalence.

## Risks

- The API surface is wide and comparison-policy-heavy, so subtle changes in one method can affect foldability decisions across many unrelated tests.
- `func_checker` stores mutable maps and cached limits internally; it is not a stateless utility and must be used with a consistent source/target pairing.
- The distinction between `OP_MEMORY` and `OP_NORMAL` is fundamental. Misclassification by callers or helper code would invalidate the comparison model.

## Test/Build Signals

- The exposed logging macros indicate that detailed dump-based diagnosis is expected during testing.
- The separate statement comparator methods create obvious unit-style seams for targeted regression cases, especially around calls, switches, labels, asm, and loop metadata.
- The presence of `compatible_polymorphic_types_p(...)` and ignored-node hooks signals that C++/devirtualization-related ICF tests are important consumers of this interface.
