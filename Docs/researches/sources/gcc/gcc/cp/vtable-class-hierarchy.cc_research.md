# Research: sources/gcc/gcc/cp/vtable-class-hierarchy.cc

## Purpose
`cp/vtable-class-hierarchy.cc` is the C++ front-end half of GCC's vtable verification feature. It records class hierarchy relationships for polymorphic classes, creates per-class vtable map globals, computes descendant closures, and synthesizes initialization code that registers valid vtable pointers with the runtime verification library.

## Important APIs/data structures
- Runtime-facing declaration builders:
  - `vtv_build_vtable_verify_fndecl`
  - `init_functions`
- Local helper structures:
  - `work_node`: transient linked-list node for bottom-up graph processing.
- Persistent feature state:
  - `vlt_saved_class_info`
  - `vlt_register_pairs_fndecl`
  - `vlt_register_set_fndecl`
  - statistics counters `num_calls_to_regset`, `num_calls_to_regpair`, `current_set_size`
- Key hierarchy/map functions:
  - `vtable_find_or_create_map_decl`
  - `vtv_insert_single_class_info`
  - `vtv_save_class_info`
  - `vtv_recover_class_info`
  - `update_class_hierarchy_information`
  - `vtv_compute_class_hierarchy_transitive_closure`
- Registration and init-routine generation:
  - `register_construction_vtables`
  - `register_other_binfo_vtables`
  - `register_all_pairs`
  - `vtv_register_class_hierarchy_information`
  - `vtv_generate_init_routine`
- Core graph/map structures live outside this file in `vtable-verify.h`, notably `vtv_graph_node` and `vtbl_map_node`.

## Control flow
The file supports a staged pipeline.

During front-end class discovery:
1. `vtv_save_class_info` collects relevant record types.
2. `vtv_recover_class_info` replays that list later, calling `vtv_insert_single_class_info`.
3. `vtv_insert_single_class_info` ensures each class has a vtable map variable and records base/derived relationships.

For hierarchy closure:
1. `vtv_compute_class_hierarchy_transitive_closure` walks the recorded class graph bottom-up.
2. It uses `work_node`, `add_to_worklist`, and `find_and_remove_next_leaf_node` to process children before parents.
3. Each node accumulates a descendants bitmap containing itself and all reachable derived classes.

For runtime integration:
1. `vtv_build_vtable_verify_fndecl` and `init_functions` build declarations for runtime hooks like `__VLTVerifyVtablePointer`, `__VLTRegisterSet`, and `__VLTRegisterPair` or their debug variants.
2. `vtv_generate_init_routine` creates a constructor or preinit routine.
3. `register_all_pairs` and related helpers gather vtable addresses for each class hierarchy and emit registration calls into that routine.
4. `vtable_find_or_create_map_decl` creates hidden, preserved `.vtable_map_vars` globals that the runtime fills with verification sets.

The file therefore bridges compile-time class metadata and emitted runtime initialization code.

## Dependencies
- Front-end internals: `cp-tree.h`, `stor-layout.h`, `gimplify.h`, `tree-iterator.h`
- VTV shared data structures: `vtable-verify.h`
- Symbol/output infrastructure: `stringpool.h`, `cgraph.h`, `output.h`
- Generated GTY support: `gt-cp-vtable-class-hierarchy.h`

## Integration points
- Controlled by `flag_vtable_verify` and related debug/preinit options.
- Cooperates with runtime library entry points in libstdc++/libsupc++ (`__VLTVerifyVtablePointer`, `__VLTRegisterSet`, `__VLTRegisterPair`, permission toggling logic noted in comments).
- Creates global variables and constructor/preinit routines that flow into GCC's symbol table and varpool/cgraph machinery.
- Relies on class/vtable metadata from the C++ front end, especially `TYPE_BINFO`, `BINFO_VTABLE`, `CLASSTYPE_VTABLES`, and base-class iteration.

## Risks
- The feature spans compile-time graph construction and runtime registration; inconsistencies between class hierarchy bookkeeping and emitted vtable addresses would cause false traps or missed corruption.
- Duplicate registration suppression is subtle and offset-sensitive (`check_and_record_registered_pairs`), especially for secondary/construction vtables.
- Section placement, hidden visibility, COMDAT handling, and preinit-vs-constructor behavior are platform-sensitive.
- The descendants closure algorithm assumes an acyclic, well-formed class hierarchy graph with correct child/parent counts.
- This file owns only part of the VTV system; changes must stay aligned with shared definitions in `vtable-verify.h` and runtime code outside this subset.

## Test/build signals
- Build signal: successful compilation requires tight agreement with C++ front-end tree structures, GTY metadata, and VTV shared declarations.
- Behavioral signals come from `-fvtable-verify` tests, emitted constructor/preinit inspection, runtime verification behavior, and class hierarchy cases involving multiple inheritance, virtual bases, and secondary vtables.
- Dump/logging hooks and the debug runtime variant provide extra diagnostics when investigating mismatched registrations.
