# Research: sources/gcc/gcc/ipa-icf-gimple.cc

## Purpose

`ipa-icf-gimple.cc` implements the GIMPLE-level semantic comparator used by GCC's interprocedural identical code folding (ICF). Its job is to decide whether two function bodies are semantically equivalent enough to be folded together, despite differences in SSA numbering, declaration identity, labels, or some structurally different but equivalent memory references.

## Important APIs and Data Structures

- `ipa_icf_gimple::func_checker`: the main comparator class.
- Constructor `func_checker(source_func_decl, target_func_decl, ...)`: initializes SSA-name mapping tables and comparison options.
- `compare_bb(...)`: top-level basic-block comparator for statement-by-statement equivalence.
- Statement-specific comparators:
  - `compare_gimple_call(...)`
  - `compare_gimple_assign(...)`
  - `compare_gimple_cond(...)`
  - `compare_gimple_label(...)`
  - `compare_gimple_switch(...)`
  - `compare_gimple_return(...)`
  - `compare_gimple_goto(...)`
  - `compare_gimple_resx(...)`
  - `compare_gimple_asm(...)`
- Operand/declaration helpers:
  - `compare_operand(...)`
  - `operand_equal_p(...)`
  - `compare_decl(...)`
  - `compare_variable_decl(...)`
  - `compare_ssa_name(...)`
  - `compare_edge(...)`
  - `compare_loops(...)`
- Memory-access analysis:
  - `classify_operands(...)`
  - `get_operand_access_type(...)`
  - `safe_for_total_scalarization_p(...)`
- Type checks:
  - `compatible_types_p(...)`
  - `compatible_polymorphic_types_p(...)`
- Internal maps:
  - `m_source_ssa_names`, `m_target_ssa_names`
  - `m_edge_map`
  - `m_decl_map`
  - `m_label_bb_map`

The file also defines logging helpers such as `return_false_with_message_1`, `return_with_result`, and `return_different_stmts_1`, which make failed equivalence checks diagnosable under `TDF_DETAILS`.

## Control Flow

The comparator begins by building SSA-version maps sized to both functions. During comparison, labels are preprocessed by `parse_labels(...)`, which maps each `LABEL_DECL` to its basic-block index so equivalent labels can be recognized independent of identity.

`compare_bb(...)` is the main dispatcher:

- It iterates non-debug statements in lockstep across the two basic blocks.
- It checks EH region numbers and GIMPLE codes.
- It dispatches each pair to a statement-specific comparator.
- After statement comparison, it verifies loop metadata with `compare_loops(...)`.

Operand comparison is layered:

- `compare_operand(...)` first distinguishes memory vs normal operands.
- For memory operands, it converts both trees to `ao_ref` and delegates to `compare_ao_refs(...)`, with optional TBAA sensitivity controlled by `m_tbaa`.
- If alias-object comparison says the references are equal only modulo total scalarization, `safe_for_total_scalarization_p(...)` decides whether that transformation is still safe.
- For normal operands, it falls back to `operand_equal_p(...)`.

`operand_equal_p(...)` overrides the generic comparator to treat GCC IR identities structurally:

- `FUNCTION_DECL` is assumed equivalent because symbol-table pairing is already known.
- `VAR_DECL`, `PARM_DECL`, `RESULT_DECL`, and `CONST_DECL` are checked through declaration maps.
- `SSA_NAME` is compared through a bijective version mapping in `compare_ssa_name(...)`.
- `LABEL_DECL` is compared by mapped basic-block index, not pointer identity.

`compare_gimple_call(...)` is one of the most involved paths. It checks:

- callee expression equivalence,
- internal-vs-normal call classification and function type compatibility,
- call flags such as tail-call, thunk, `must_tail`, control-altering, `alloca_for_var`, and vararg-pack bits,
- static chain equivalence,
- every call argument plus varargs-type compatibility,
- returned LHS type for internal calls,
- `ipa_edge_args_sum` jump-function equivalence for ordinary calls.

Other statement comparators are narrower but strict:

- assignments compare RHS opcode and every operand,
- conditions compare opcode and both sides,
- switches compare index, low/high case ranges, and label expressions,
- asm statements require nearly exact structural equality and explicitly reject goto asm.

## Dependencies

The implementation depends on several middle-end subsystems:

- GIMPLE/SSA/callgraph: `gimple.h`, `ssa.h`, `cgraph.h`
- pretty printing and dumps: `gimple-pretty-print.h`
- EH and loop metadata: `tree-eh.h`, `cfgloop.h`
- alias and object-reference comparison: `tree-ssa-alias-compare.h`
- tree scalar replacement checks: `tree-sra.h`
- IPA jump-function support: `ipa-cp.h`, `ipa-prop.h`
- attribute/type utilities: `attribs.h`, `fold-const.h`

This makes the comparator sensitive not just to syntax but also to alias semantics, loop metadata, and IPA-propagation side data.

## Integration Points

- The surrounding ICF pass uses `func_checker` as its semantic-equivalence engine when candidate functions hash into the same bucket.
- Symbol-table matching must already be established for function decls before body comparison starts.
- `ipa_edge_args_sum` integration means the comparator is aware of propagated jump-function facts, not just raw GIMPLE syntax.
- Alias analysis and TBAA are optional comparison dimensions through the `m_tbaa` flag.
- Scalar replacement (`tree-sra`) constrains when memory accesses can be considered equivalent modulo scalarization.

## Risks

- The comparator is intentionally conservative. Small metadata mismatches in EH regions, loop attributes, or call flags block folding even if generated code might still be close.
- Memory comparison depends on alias/object-reference normalization. If alias info changes, ICF decisions can change without source-level differences.
- Total-scalarization reasoning is subtle: allowing two references to compare equal when scalarization would copy the same data is safe only if the size limit and SRA query remain correct.
- Call comparison mixes structural GIMPLE checks with IPA jump-function equivalence. If those side summaries are stale or missing asymmetrically, semantically equal functions may fail comparison.
- Label handling assumes the BB-index map is the right abstraction for non-local gotos and structured control flow; that is correct for this pass, but fragile if CFG invariants shift.

## Test/Build Signals

- Failure paths are heavily instrumented by `dump_file` and `TDF_DETAILS`, which is the primary runtime signal for why two functions failed to fold.
- The file contains many explicit mismatch strings such as `"EH regions are different"` and `"jump function mismatch"`, which are useful anchors for targeted regression tests.
- Unsupported constructs are explicit, for example goto asm comparison returning false, so ICF tests involving inline asm should expect conservative non-folding.
- Because the comparator touches loop metadata, alias analysis, and jump functions, meaningful regression coverage requires optimization-enabled builds rather than syntax-only front-end tests.
