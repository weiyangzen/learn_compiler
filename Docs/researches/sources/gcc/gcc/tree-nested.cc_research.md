# Research: sources/gcc/gcc/tree-nested.cc

## Purpose
`tree-nested.cc` lowers GCC nested functions from lexical nesting into explicit GIMPLE-level runtime structures. Its core job is to replace implicit access to outer scopes with explicit nonlocal frame records, static-chain traversals, rewritten calls, and trampoline or descriptor setup so nested functions can be compiled independently and still preserve semantics.

## Important APIs/Data Structures
- `nested_function_sum`: a `function_summary<nested_function_info *>` that records origin and sibling relationships between `cgraph_node`s representing nested functions.
- `nested_function_info::{get,get_create,release}` plus `maybe_record_nested_function` and `unnest_function`: entry points for maintaining the cgraph-side summary of nested relationships.
- `nesting_info`: the main lowering state for one function in the nesting tree. It tracks outer/inner relations, field and debug-var maps, frame/chain declarations, OpenMP and trampoline state, and suppression bitmaps.
- `build_addr` and `insert_field_into_struct`: small exported helpers used to materialize addresses and append fields to frame records.
- `create_nesting_tree`: recursively builds the lowering tree from nested `cgraph_node`s and also marks functions with nested variably modified types as uninlinable and `noclone`.
- `get_static_chain`, `get_frame_field`, and `get_nonlocal_debug_decl`: central accessors for turning an outer-scope reference into explicit chain traversal plus frame-field access.
- `convert_nonlocal_reference_op` / `convert_nonlocal_reference_stmt`: rewrite reads, writes, OpenMP clauses, and other tree operands that refer to outer-function decls.
- `convert_local_reference_op` / `convert_local_reference_stmt`: complementary rewrites for references that must become local temporaries or local debug-visible aliases after nonlocal lowering.
- `convert_all_function_calls`: iterates until call sites, static-chain arguments, and nested function address-taking are stabilized.
- `finalize_nesting_tree_1`: lays out frame objects, emits initialization statements, copies remapped parameters into the frame, wires chain fields, and creates trampoline or descriptor init/cleanup calls.
- `lower_nested_functions`: exported pass driver for the whole lowering pipeline.

## Control Flow
`lower_nested_functions` exits early if the function has no nested callees in the cgraph summary. Otherwise it gimplifies the root and nested bodies, builds a `nesting_info` tree, then performs multiple whole-tree walks in a fixed order: nonlocal reference conversion, local reference conversion, nonlocal goto lowering, call conversion, finalization, unnesting, and cleanup. The order matters because later stages rely on fields and frame state discovered by earlier walks, and some stages can become no-ops if no true cross-scope interaction exists.

Within the tree construction phase, `create_nesting_tree` recursively mirrors lexical nesting and precomputes a few policy decisions, including the variably modified type check that disables inlining/cloning for problematic contexts. During rewriting, helpers such as `get_static_chain` and `get_frame_field` synthesize the chain walk needed to reach the right ancestor frame, optionally spilling intermediates with temporaries inserted before the current GIMPLE statement.

The finalization phase is the materialization step. `finalize_nesting_tree_1` appends a debugger-oriented frame-base field, lays out the frame type and frame decl, emits stores for captured parameters and chain pointers, and emits builtin-based initialization for either heap or stack trampolines. Cleanup calls for heap trampolines are accumulated separately so scope exit can release them.

## Dependencies
- GCC tree/GIMPLE infrastructure: `tree.h`, `gimple.h`, `gimple-iterator.h`, `gimple-walk.h`, `tree-cfg.h`, `gimple-low.h`.
- Callgraph and symbol metadata: `cgraph.h`, `symbol-summary.h`, `symtab-thunks.h`.
- Layout and folding helpers: `stor-layout.h`, `fold-const.h`, `explow.h`.
- Frontend/runtime hooks: `langhooks.h`, `target.h`, `attribs.h`, `gomp-constants.h`.
- Diagnostics and dumps: `diagnostic.h`, `dumpfile.h`.

## Integration Points
- The file exports summary and lowering helpers declared in `tree-nested.h`, so other GCC stages can record nested functions early and invoke lowering later.
- It mutates `cgraph_node` nesting metadata through `maybe_record_nested_function` and `unnest_function`, making it part of the symtab construction and post-lowering cleanup path.
- It relies on builtin functions such as `BUILT_IN_DWARF_CFA`, `BUILT_IN_INIT_TRAMPOLINE`, and heap-trampoline builtins, so backend and runtime support constrain what lowering can emit.
- OpenMP-specific clause rewriting is embedded in the conversion walkers, so nested-function lowering is also part of keeping OMP lowering semantically correct for captured variables.
- Debug info is preserved by manufacturing replacement decls with `DECL_VALUE_EXPR`, meaning later DWARF generation depends on these synthesized aliases.

## Risks
- The pass is order-sensitive: changing walker sequencing or finalization timing can silently break captured-variable accesses, static-chain correctness, or nonlocal goto support.
- Variably modified types and frame alignment are special cases throughout the file; incorrect remapping here can break both semantics and debug info.
- Trampoline handling is target- and mode-dependent, with distinct heap and stack paths. Regressions can show up only on backends that require executable trampolines or special static-chain conventions.
- The code mixes semantic lowering with debug preservation and OpenMP clause rewriting, so apparently local edits can introduce hard-to-diagnose cross-feature regressions.

## Test/Build Signals
- Dump support is explicit via `TDI_nested`; useful signals are the nested-function dump header, iteration counts from call conversion, and rewritten frame/call sequences in `-fdump-tree-nested` output.
- Build-time correctness depends on successful GIMPLE revalidation after inserted temporaries, call rewrites, and frame stores; malformed statements will usually surface as verifier or gimplification failures in later GCC passes.
- Runtime-sensitive coverage should include nested variable capture, nested function pointers, heap and stack trampoline modes, nonlocal goto, OpenMP captured variables, and functions with variably modified types.
