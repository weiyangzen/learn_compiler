# Research: sources/gcc/gcc/cp/optimize.cc

## Purpose
`optimize.cc` implements GCC C++ front-end tree-level body cloning for constructors and destructors. It updates cloned parameter metadata, duplicates or aliases constructor/destructor bodies, synthesizes deleting-destructor wrappers, and optionally converts clone bodies into thunk-like forwarding functions so the front end can reduce duplication while preserving ABI-specific ctor/dtor variants.

## Important APIs/data structures
- `update_cloned_parm(tree parm, tree cloned_parm, bool first)`: copies debug/source and semantic properties from an original parameter to its clone, including abstract origin, addressability, by-reference status, readonly bit, name, location, type, and gimple-register status.
- `cxx_copy_decl(tree decl, copy_body_data *id)`: wrapper around `copy_decl_no_change` that also deep-copies `DECL_VALUE_EXPR` for artificial OpenMP-privatized members.
- `clone_body(tree clone, tree fn, void *arg_map)`: duplicates a High GIMPLE saved tree from `fn` into `clone` using `copy_tree_body_r` and a declaration remapping hash map.
- `build_delete_destructor_body(tree delete_dtor, tree complete_dtor)`: creates a deleting destructor body that invokes the complete destructor and then `operator delete`, or delegates entirely to destroying delete when present.
- `cdtor_comdat_group(tree complete, tree base)`: derives the shared `*[CD]5*` COMDAT group name for compatible base/complete ctor/dtor variants by rewriting the mangled-name discriminator.
- `can_alias_cdtor(tree fn)`: decides whether base and complete ctor/dtor clones may become same-body aliases based on target alias support, virtual-base presence, and linkage/comdat constraints.
- `populate_clone_array(tree fn, tree *fns)`: scans nearby clone declarations and classifies them as base, complete, or deleting variants.
- `maybe_thunk_body(tree fn, bool force)`: replaces clone bodies with tiny forwarding wrappers when allowed or required.
- `clone_attrs(tree attrs)`: copies attributes while dropping decl-unique attributes like `alias` and `ifunc`.
- `maybe_clone_body(tree fn)`: main exported decision point; clones ctor/dtor bodies, emits aliases or deleting-dtor wrappers, and returns whether the original body still needs further processing.
- Core transient structures and services:
  - `copy_body_data`: body-copy configuration object used by generic tree-cloning code.
  - `hash_map<tree, tree>`: parameter/result remap table from original decls to clone decls or synthesized constants.
  - `cgraph_node` / `symtab_node`: callgraph and COMDAT-group integration objects for aliasing and emission decisions.

## Control flow
1. `maybe_clone_body` first rejects non-ctor/dtor functions, then gathers the base/complete/deleting clone set with `populate_clone_array`.
2. It computes whether cloning is constrained by `tree_versionable_function_p`, updates clone metadata such as source locations, visibility, attributes, section names, and parameter origins, and checks whether aliasing is possible via `can_alias_cdtor`.
3. If aliasing is not possible, `maybe_thunk_body` may synthesize thunk-like forwarding bodies instead. That path validates constraints such as non-variadic signatures, configures linkage/COMDAT state, builds argument vectors, generates wrapper calls with `CALL_FROM_THUNK_P`, and emits deleting-destructor bodies specially.
4. If regular cloning proceeds, `maybe_clone_body` emits DWARF abstract info for the original, starts each clone as a pre-parsed function, and then chooses among three strategies:
   - deleting destructor: `build_delete_destructor_body`
   - same-body alias for compatible complete/base pairs
   - full body copy through `clone_body`
5. For full body copies, it constructs a declaration map from original parameters to clone parameters, synthesized in-charge constants, VTT remaps, null VTT placeholders, and null-lvalue stand-ins for omitted inheriting-ctor parameters; if the target ABI returns `this`, it also remaps the result decl.
6. `clone_body` walks `DECL_SAVED_TREE (fn)` with `copy_tree_body_r`, optionally also remaps static-local initializers for base/complete ctor/dtor variants, and appends the transformed statements to the clone.
7. Each generated clone is finalized with `finish_function`, callgraph emission helpers (`expand_or_defer_fn`, `expand_or_defer_fn_1`, `emit_associated_thunks`), and block abstract-origin linking back to the original function body.

## Dependencies
- Includes major GCC front-end and middle-end headers: `cp-tree.h`, `decl.h`, `cgraph.h`, `debug.h`, `tree-inline.h`, `tree-iterator.h`, `attribs.h`, plus target and core system headers.
- Relies heavily on GCC tree APIs/macros (`DECL_ARGUMENTS`, `TREE_CHAIN`, `DECL_SAVED_TREE`, `TREE_PUBLIC`, `TREE_NOTHROW`, `BLOCK_ABSTRACT_ORIGIN`, etc.).
- Uses C++ front-end ABI helpers and identifiers such as `base_ctor_identifier`, `complete_dtor_identifier`, `vtt_parm_identifier`, `in_charge_arg_for_name`, `ctor_omit_inherited_parms`, and `build_cxx_call`.
- Integrates with target hooks through `targetm.cxx.cdtor_returns_this()` and alias support via `TARGET_SUPPORTS_ALIASES`.
- Uses callgraph/symtab machinery for COMDAT grouping, same-body aliasing, and deferred emission.

## Integration points
- Called during C++ front-end function finishing for constructor and destructor variants generated by ABI lowering.
- Cooperates with debug generation by setting `DECL_ABSTRACT_ORIGIN` on parameters/clones and calling `debug_hooks->deferred_inline_function`.
- Interacts with attribute handling through `clone_attrs`, preserving most function attributes while discarding alias-specific ones that must remain unique.
- Uses front-end statement builders such as `add_stmt`, `build2`, `build1`, `c_build_bind_expr`, and `start_preparsed_function` to generate valid tree bodies before the middle end sees them.
- Hooks into mangling alias generation and COMDAT organization, especially when unified ctor/dtor implementations share the `*[CD]5*` group.

## Risks
- ABI correctness is fragile here: incorrect in-charge/VTT remapping, result handling, or COMDAT grouping can produce miscompiled constructors/destructors or linker-visible ABI mismatches.
- The file mixes front-end trees, debug metadata, and callgraph/linkage policy, so a change in one area can silently invalidate another.
- `cdtor_comdat_group` assumes a very specific mangled-name difference pattern and asserts on deviations; ABI naming changes would require synchronized updates.
- Thunk generation explicitly avoids introducing temporaries or copy-constructor calls; regressions there could change observable semantics or exception behavior.
- Alias decisions depend on target capabilities, virtual-base layout, and vague-linkage rules, making this code sensitive to target-specific and linkage-specific edge cases.
- Full cloning may be disallowed for functions with non-copyable bodies (for example label-address-based static initializers); mishandling that path risks duplicate-body bugs or late `sorry` diagnostics.

## Test/build signals
- Constructor/destructor ABI tests, COMDAT/linkage tests, and target-specific aliasing tests are direct validation points for this file.
- The deleting-dtor path is sensitive to destroying-delete support, so modern C++ deallocation tests exercise this code.
- Debug-info tests likely depend on `DECL_ABSTRACT_ORIGIN` propagation and deferred inline-function emission performed here.
- Internal assertions around clone classification, mangled-name differences, and VTT handling suggest checking builds are expected to catch invariant violations early.

