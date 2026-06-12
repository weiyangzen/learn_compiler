# Research: sources/gcc/gcc/ipa-param-manipulation.cc

## Purpose

`ipa-param-manipulation.cc` implements the machinery GCC uses to rewrite function signatures and corresponding call sites during IPA transformations. It supports parameter removal, copying, splitting aggregates into synthetic parameters, adding new parameters, converting methods to plain functions when `this` no longer survives, and optionally dropping the return value. It also maintains enough bookkeeping to keep cloned bodies, redirected call edges, SSA names, and debug info coherent after those transformations.

This file is the operational layer underneath transforms such as IPA-SRA, IPA-CP-driven signature changes, clone materialization, and inlining-time parameter rewrites.

## Important APIs/Data Structures

### Parameter adjustment metadata

- `ipa_param_prefixes` and `ipa_param_op_names` define stable textual naming for synthesized parameters and dump output.
- `ipa_adjusted_param` is not defined here, but this file assumes its operations:
  - `IPA_PARAM_OP_COPY`
  - `IPA_PARAM_OP_NEW`
  - `IPA_PARAM_OP_SPLIT`
- `ipa_param_adjustments` provides the high-level signature-edit plan. Important methods implemented here include:
  - `type_attribute_allowed_p`
  - `get_max_base_index`
  - `get_surviving_params`
  - `get_updated_indices`
  - `get_original_index`
  - `first_param_intact_p`
  - `method2func_p`
  - `build_new_function_type`
  - `adjust_decl`
  - `modify_call`
  - `dump` / `debug`

### Call-edge bookkeeping

- `pass_through_split_map` records how a split portion of an original argument maps to a new argument position.
- `ipa_edge_modification_info` stores:
  - `index_map`
  - `pass_through_map`
  - `always_copy_delta`
- `ipa_edge_modification_sum` is a `call_summary` that preserves those mappings across edge duplication and clone trees.

This summary exists because clone materialization and later edge redirection may both alter actual arguments; the second step needs to know what the first step already did.

### Body-rewrite engine

- `ipa_param_body_adjustments` is the main body-level rewriter. It owns:
  - original and new parameter declarations/types,
  - replacement mappings for split/removed parameters,
  - dead statement and dead SSA tracking,
  - debug-expression remapping,
  - optional initialization statements for aggregate constants.

Key helpers include:

- `common_initialization`
- `modify_formal_parameters`
- `modify_cfun_body`
- `modify_gimple_stmt`
- `modify_call_stmt`
- `modify_assignment`
- `modify_expression`
- `reset_debug_stmts`
- `perform_cfun_body_modifications`
- `append_init_stmts`

## Control Flow

### 1. Build an adjustment plan

At the signature level, callers provide a vector of `ipa_adjusted_param` entries. `fill_vector_of_new_param_types` derives the new parameter type list from the original parameter list plus those operations. `build_adjusted_function_type` then constructs a new function or method type, optionally dropping now-invalid attributes if arguments changed.

`ipa_param_adjustments::adjust_decl` applies the type-level rewrite to a copied `FUNCTION_DECL`, clears builtin/virtual/language-specific state when needed, and strips decl attributes that no longer make sense after a signature change.

### 2. Rewrite call sites

`ipa_param_adjustments::modify_call` rewrites one `gcall` according to the adjustment plan. The function:

- reads any prior edge-modification summary,
- constructs a new argument vector,
- forwards untouched arguments,
- synthesizes split arguments by building `MEM_REF` accesses or temporaries,
- optionally drops the old call LHS when return removal is requested,
- updates call graph references if asked,
- removes or updates edge-modification state afterward.

This function is careful about pass-through splits, alignment, aggregate slicing, and debug binds for optimized-away parameters.

### 3. Prepare body-level replacements

`ipa_param_body_adjustments::common_initialization` is the main constructor-time setup path. It:

- snapshots old parameters and types,
- creates new parameter declarations,
- computes replacement mappings for split/removed parameters,
- imports IPA-CP aggregate constants when relevant,
- creates replacement local vars for removed parameters,
- marks dead statements/SSAs,
- prepares debug-expression support.

This setup is used both for standalone body rewrites and for tree-function-versioning clone materialization.

### 4. Rewrite function bodies

`modify_cfun_body` walks the CFG block by block:

- PHI results may get replacement SSA names when they belonged to removed parameters.
- Each statement is sent through `modify_gimple_stmt`.
- `modify_gimple_stmt` dispatches by GIMPLE kind:
  - `GIMPLE_RETURN`
  - `GIMPLE_ASSIGN`
  - `GIMPLE_CALL`
  - `GIMPLE_ASM`
- rewrites may insert extra conversion statements,
- SSA defs associated with removed parameters are remapped,
- EH cleanup is triggered if needed.

For standalone rewrites, `perform_cfun_body_modifications` wraps:

1. `modify_formal_parameters`
2. `modify_cfun_body`
3. `reset_debug_stmts`

and returns whether the CFG changed.

### 5. Preserve clone/edge coherence

When clone materialization has already modified some arguments, `record_argument_state` and `record_argument_state_1` persist that mapping into `ipa_edge_modifications`. Later redirection or additional call rewrites can then compose new changes on top instead of assuming the original actual-argument layout.

### 6. Cleanup

- `ipa_edge_modifications_finalize` frees the call-summary structure that otherwise lives until end of compilation.
- `ipa_release_ssas_in_hash` releases removed SSA names in deterministic version order.

## Dependencies

This file sits in the middle of many GCC middle-end subsystems:

- GIMPLE and CFG manipulation: `gimple.h`, `gimple-iterator.h`, `tree-cfg.h`, `tree-eh.h`, `gimplify-me.h`.
- SSA maintenance: `ssa.h`, `tree-ssa.h`, `tree-phinodes.h`.
- Call graph and cloning: `cgraph.h`, `symbol-summary.h`, `symtab-clones.h`, `tree-inline.h`.
- Type/layout and folding helpers: `fold-const.h`, `stor-layout.h`, `cfgexpand.h`.
- IPA metadata: `ipa-param-manipulation.h`, `ipa-cp.h`, `ipa-prop.h`.
- Attributes/debug semantics: `attribs.h`, `attr-callback.h`, `print-tree.h`, `gimple-pretty-print.h`.

The file also assumes close semantic cooperation with IPA-SRA and IPA-CP even when their core algorithms live elsewhere.

## Integration Points

- IPA-SRA uses this machinery to split or remove parameters and rewrite bodies/calls accordingly.
- IPA-CP feeds aggregate-constant replacement information into `common_initialization`.
- Clone materialization and `tree_function_versioning` use the constructors that accept `copy_body_data`.
- Call graph edge redirection depends on `ipa_edge_modifications` summaries to understand already-modified argument layouts.
- `ipa-modref.cc` consumes parameter-adjustment mappings later in `update_signature`, so summary repair and signature rewriting must agree on index semantics.
- Debug info consumers rely on `reset_debug_stmts`, debug-bind insertion, and dead-SSA expression reconstruction to avoid losing user-visible variable provenance.

## Risks

- This file encodes many subtle invariants between original, previous-clone, and current parameter indices. Bugs in `index_map`, `pass_through_map`, or `always_copy_delta` composition would silently miswire arguments.
- Signature rewriting has to preserve ABI-relevant type/alignment details. The split-argument path builds new `MEM_REF`s and alignment-adjusted types, which is correctness-sensitive.
- The code deliberately supports partially transformed intermediate states during clone materialization. That makes ordering assumptions fragile and raises maintenance cost.
- Debug-info preservation is complex and intertwined with dead-SSA pruning. Regressions here may not break code generation but can degrade debuggability significantly.
- `modify_cfun_body` can change EH structure and SSA ownership; downstream passes must still see a valid body after rewrites.
- Several comments document graceful handling of invalid or mismatched calls/types rather than rejecting them. Those fallback paths reduce ICE risk but may hide unusual corner-case behavior.

## Test/Build Signals

- Successful compilation of clone-heavy IPA paths is the first build signal, especially scenarios involving IPA-SRA, IPA-CP, and function versioning.
- Useful behavioral tests include:
  - parameter removal with dead SSA cleanup,
  - aggregate split parameters passed by value and by reference,
  - method-to-function conversion,
  - return-value removal,
  - nested clone materialization with edge redirection,
  - debug info retention for removed parameters.
- `dump_file` and `TDF_DETAILS` output are major diagnostics; the file emits detailed traces for adjusted parameters, rewritten calls, replacement expressions, and SSA remapping.
- The deterministic SSA release helper (`ipa_release_ssas_in_hash`) is a signal that this code cares about reproducibility/stability; ordering-sensitive test failures would be relevant here.
