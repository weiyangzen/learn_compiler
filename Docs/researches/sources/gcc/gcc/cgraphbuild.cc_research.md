# Research: sources/gcc/gcc/cgraphbuild.cc

## Purpose
`cgraphbuild.cc` builds and refreshes callgraph edges and symbol references from GIMPLE bodies and variable initializers. It is the bridge from concrete statements and EH metadata to the abstract `cgraph_node`, `cgraph_edge`, and `ipa_ref` structures declared in `cgraph.h`.

## Important APIs/Data Structures
- `record_reference_ctx` carries the current varpool target and an `only_vars` mode for initializer walking.
- `record_reference` is the tree walker callback for static initializers. It canonicalizes constructor values, detects address-taken function or variable references, and emits `IPA_REF_ADDR` links through the owning `varpool_node`.
- `record_type_list` and `record_eh_tables` scan exception metadata to add references to typeinfo variables and personality functions.
- `compute_call_stmt_bb_frequency` converts a basic-block count into the cgraph frequency scale used on edges.
- `mark_address`, `mark_load`, and `mark_store` are operand callbacks for `walk_stmt_load_store_addr_ops`; they map memory uses to `IPA_REF_ADDR`, `IPA_REF_LOAD`, or `IPA_REF_STORE`.
- `cgraph_node::record_stmt_references` is the file’s reusable per-statement entry point for non-call references.
- `pass_build_cgraph_edges`, `pass_rebuild_cgraph_edges`, and `pass_remove_cgraph_callee_edges` are GIMPLE passes that build edges initially, rebuild them after non-updating transforms, or strip them entirely.
- `record_references_in_initializer`, `cgraph_edge::rebuild_edges`, and `cgraph_edge::rebuild_references` are utility entry points used outside the initial build pass.

## Control Flow
- During `pass_build_cgraph_edges::execute`, the current function’s CFG is traversed block by block. For each non-debug statement:
  direct calls create `cgraph_edge` objects via `node->create_edge`, unresolved calls create indirect edges via `create_indirect_edge`, and all statements feed into `record_stmt_references`.
- The same pass adds explicit address references for OpenMP child functions attached to `GIMPLE_OMP_PARALLEL` and `GIMPLE_OMP_TASK` statements.
- After statement scanning, the pass finalizes eligible local static variables with `varpool_node::finalize_decl` and records exception-table references through `record_eh_tables`.
- `record_references_in_initializer` handles static initializers separately by walking `DECL_INITIAL`, rewriting `DECL_VALUE_EXPR` proxies when necessary, and creating callgraph/varpool references without needing a GIMPLE body.
- `cgraph_edge::rebuild_edges` is the destructive refresh path: it removes existing callees and references, resets the node execution count from the entry block, rescans the CFG, and then re-adds EH references.
- `cgraph_edge::rebuild_references` is the lighter refresh path: it preserves speculative references needed by later edge expansion, removes the rest, then rescans statements and EH data.
- `pass_remove_cgraph_callee_edges::execute` is an even more destructive cleanup hook used when callers/callees must be invalidated before later reconstruction.

## Dependencies
- The file depends on GCC’s tree and GIMPLE subsystems (`tree.h`, `gimple.h`, `gimple-iterator.h`, `gimple-walk.h`, `gimple-fold.h`), CFG utilities, and EH metadata (`except.h`).
- It uses `cgraph.h` APIs extensively for node lookup/creation, edge creation, and reference creation.
- The build-pass classes depend on the generic pass framework from `tree-pass.h`.

## Integration Points
- The implementation is tightly coupled to [sources/gcc/gcc/cgraph.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cgraph.h) because it fills the data structures declared there.
- Rebuild utilities are intended for optimization passes that mutate statements without incrementally maintaining the callgraph.
- The callback-aware logic in `mark_address` integrates with clone/callback edge machinery from [sources/gcc/gcc/cgraphclones.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cgraphclones.cc) by redirecting address-taken references toward callback clones when an existing edge advertises `has_callback`.
- `varpool_node::finalize_decl` and initializer scanning connect function-body discovery with static-variable reachability and output decisions elsewhere in GCC.

## Risks
- Correctness depends on this scanner seeing every relevant statement form. Missing special cases would silently under-approximate references and break later reachability or IPA assumptions.
- `rebuild_edges` drops and recreates state wholesale; any pass that stores out-of-band pointers to old edges or refs can be invalidated.
- The callback adjustment inside `mark_address` assumes a matching callback edge exists and that clone relationships are already coherent.
- Initializer handling mutates trees by replacing `DECL_VALUE_EXPR` proxies with `unshare_expr` results during traversal; bugs there would be hard to localize because they happen before GIMPLE lowering.

## Test/Build Signals
- The file defines concrete GIMPLE passes (`*build_cgraph_edges`, `*rebuild_cgraph_edges`, `*remove_cgraph_callee_edges`), which are build-time integration points in the pass pipeline rather than standalone tests.
- Assertions such as `gcc_assert (!node->inlined_to)` in `rebuild_edges` provide invariant checking in assert-enabled builds.
- There is no dedicated unit test code in this file; practical validation comes from successful CFG scanning, later IPA consumers, and cgraph verification routines declared in `cgraph.h`.
