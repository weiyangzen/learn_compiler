# Research: sources/gcc/gcc/gimple-ssa.h

## Purpose
This header defines the small set of GIMPLE/SSA bridge data structures and inline helpers that sit between generic GIMPLE representation and SSA-specific bookkeeping. It is foundational infrastructure rather than a pass: it exposes the per-function `gimple_df` state and convenience helpers for virtual operands and statement updates.

## Important APIs/data structures
- `struct tm_restart_node`: maps a `gimple *stmt` to a transaction restart label or label list.
- `struct tm_restart_hasher`: GGC-aware hasher/equality helper for `tm_restart_node *`.
- `extern void gt_ggc_mx(gimple *&)` and `gt_pch_nx(gimple *&)`: GC/PCH hooks for `gimple *`.
- `struct ssa_name_hasher`: hashes SSA names by the UID of the underlying variable declaration and compares them on the same basis.
- `struct gimple_df`: the central per-function GIMPLE dataflow state. Important fields include:
  - `vec<tree, va_gc> *ssa_names`
  - `tree vop`
  - `pt_solution escaped`, `escaped_return`
  - `hash_map<tree, tree> *decls_to_pointers`
  - `vec<tree, va_gc> *free_ssanames`
  - `vec<tree, va_gc> *free_ssanames_queue`
  - `hash_table<ssa_name_hasher> *default_defs`
  - flags `ssa_renaming_needed`, `rename_vops`, `in_ssa_p`, `ipa_pta`
  - `ssa_operands ssa_operands`
  - `hash_table<tm_restart_hasher> *tm_restart`
- Inline helpers:
  - `gimple_in_ssa_p(const function *)`
  - `gimple_vop(const function *)`
  - `gimple_vuse_op(const gimple *)`
  - `gimple_vdef_op(gimple *)`
  - `update_stmt(gimple *)`
  - `update_stmt_if_modified(gimple *)`
  - `update_stmt_fn(function *, gimple *)`

## Control flow
This header does not implement large algorithms, but its inline helpers define common micro-flow used all over GCC:
- `gimple_in_ssa_p` first checks that `function` and `gimple_df` exist before reading `in_ssa_p`, which makes it safe in early compiler stages.
- `gimple_vuse_op` and `gimple_vdef_op` dynamically cast to memory-op statement forms and return the corresponding virtual operand handles or null sentinels.
- `update_stmt` and `update_stmt_fn` mark statements modified and immediately refresh operand vectors through `update_stmt_operands`.
- `update_stmt_if_modified` is the lighter conditional variant used when a caller has already tracked modification state.

## Dependencies
- Includes `tree-ssa-operands.h`, which provides operand-vector types, `use_operand_p`, `def_operand_p`, and `update_stmt_operands`.
- Relies on many GCC core types being visible before inclusion: `gimple`, `tree`, `function`, `pt_solution`, `hash_map`, `hash_table`, and GC annotations/macros.
- Uses GIMPLE class hierarchy helpers such as `dyn_cast` and memory-op statement subclasses.

## Integration points
- `struct function` instances embed a `gimple_df` pointer, making this header part of the central per-function compiler state.
- Any pass that manipulates SSA names, virtual operands, or statement operands uses these helpers directly or indirectly.
- `gimple-streamer-out.cc` includes this header when emitting SSA-based GIMPLE state, and many warning/optimization passes depend on `update_stmt*` helpers after transforming statements.
- The `tm_restart` map integrates with transactional-memory handling elsewhere in GCC.

## Risks
- `gimple_df` is a dense shared state structure; incorrect mutations can corrupt SSA form globally within a function.
- The `ssa_name_hasher` compares underlying variable UIDs rather than SSA versions, which is intentional for `default_defs` but easy to misunderstand if reused carelessly.
- The inline update helpers assume `cfun` or an explicit `function *` is correct for the statement being updated; misuse across function contexts would silently damage operand metadata.
- Because these are inline utilities, bugs can become widespread quickly across many passes.

## Test/build signals
- The GC annotations (`GTY`) and explicit GC/PCH hooks are strong build-time signals that this header participates in GCC's managed memory infrastructure.
- The presence of inline helpers rather than out-of-line implementations suggests very broad usage; compile failures here would fan out across much of the GIMPLE/SSA subsystem.
- Functional validation is indirect through essentially every SSA-capable pass and through streaming, rename, and operand-maintenance tests rather than through any standalone unit in this file.
