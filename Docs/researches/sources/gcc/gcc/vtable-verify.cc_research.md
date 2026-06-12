# Research: sources/gcc/gcc/vtable-verify.cc

## Purpose
`vtable-verify.cc` implements GCC’s GIMPLE pass for virtual table pointer verification. It finds virtual dispatches, identifies the object vptr feeding the call, looks up the corresponding vtable-map variable for the declared class hierarchy, and injects a runtime verification call before the virtual call.

## Important APIs/data structures
- Global counters and state:
  - `unsigned num_vtable_map_nodes`
  - `int total_num_virtual_calls`
  - `int total_num_verified_vcalls`
  - `tree verify_vtbl_ptr_fndecl`
  - `static bool any_verification_calls_generated`
- Registration tracking:
  - `vtbl_map_node_registration_find`
  - `vtbl_map_node_registration_insert`
  - `registration_hasher`
- Vtable-map lookup and creation:
  - `vtbl_map_hasher`
  - `static vtbl_map_table_type *vtbl_map_hash`
  - `vec<vtbl_map_node *> vtbl_map_nodes_vec`
  - `vtbl_register_mangled_name`
  - `vtbl_map_get_node`
  - `find_or_create_vtbl_map_node`
- Virtual-call analysis helpers:
  - `is_vtable_assignment_stmt`
  - `extract_object_class_type`
  - `var_is_used_for_virtual_call_p`
  - `verify_bb_vtables`
- Pass object:
  - `class pass_vtable_verify : public gimple_opt_pass`
  - `make_pass_vtable_verify`

## Control flow
- The file begins by describing the full feature: compile-time collection of class/vtable relationships and runtime verification via special registration and verification routines.
- Registration helpers maintain, per class, which concrete vtable decls and offsets have already been associated with that class’s runtime map.
- `vtbl_map_hash` maps mangled class names to `vtbl_map_node` records. Anonymous namespace types are handled through parallel vectors that store synthetic mangled-name associations.
- `find_or_create_vtbl_map_node` lazily allocates a node, its graph metadata, and a per-node registration table, then appends the node to `vtbl_map_nodes_vec` with a monotonic uid.
- `verify_bb_vtables` is the core transformation:
  - iterate statements in a basic block;
  - count every `OBJ_TYPE_REF` call as a virtual call;
  - recognize preceding GIMPLE assignments that load a virtual field (`DECL_VIRTUAL_P`);
  - reject loads not actually used by a virtual call via def-use recursion;
  - recover the declared object class from the component/memory reference chain;
  - find the class’s vtable map node and associated `vtbl_map_decl`;
  - build a call to `verify_vtbl_ptr_fndecl`, with extra string arguments when debug tracing is enabled;
  - create a new SSA name for the verified vptr value, replace downstream uses of the original SSA name, and insert the call immediately after the vptr load.
- `pass_vtable_verify::execute` simply walks all basic blocks and delegates to `verify_bb_vtables`.

## Dependencies
- Core GIMPLE/SSA infrastructure: `tree.h`, `gimple.h`, `ssa.h`, `gimple-iterator.h`, `tree-pass.h`.
- Shared declarations from [sources/gcc/gcc/vtable-verify.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/vtable-verify.h).
- Relies on front-end-populated state such as `verify_vtbl_ptr_fndecl`, class hierarchy nodes, and vtable map declarations.
- Uses GCC hash tables, GC-aware vectors (`GTY`), and assertions.

## Integration points
- Shared with the C++ front end, which creates class hierarchy metadata and vtable map variables; this file explicitly references `cp/vtable-class-hierarchy.cc` in comments.
- Injects calls to runtime library entry points like `__VLTVerifyVtablePointer`; the wider feature also depends on runtime registration routines described in comments.
- Runs as a GIMPLE pass just before RTL lowering, requiring `PROP_cfg | PROP_ssa` and requesting `TODO_update_ssa`.
- Ends with `#include "gt-vtable-verify.h"`, indicating generated GC metadata participates in GCC’s garbage collection/pch system.

## Risks
- The pass relies on pattern-matching the GIMPLE shape of vptr loads and virtual calls; front-end or GIMPLE canonicalization changes can silently reduce coverage.
- `var_is_used_for_virtual_call_p` uses recursion-depth and memory-ref-depth cutoffs to avoid pathological walks. Those safeguards prevent blowups but can miss valid cases.
- Anonymous class handling depends on side tables staying in lock-step; mismatch returns `NULL_TREE` and can break lookups.
- SSA rewiring is invasive: replacing all uses of the loaded vptr with a verified SSA value must remain dominance-safe and must not disturb non-call uses unexpectedly.
- If `verify_vtbl_ptr_fndecl` or `vtbl_map_decl` is absent, the pass quietly skips instrumentation for that site.

## Test/build signals
- No selftests are embedded in this file.
- There are many `gcc_assert` checks around class typing, vtable decl extraction, and use replacement.
- Pass registration metadata (`pass_data_vtable_verify`) is a build-time signal: changes in pass manager APIs or GIMPLE pass requirements will hit this file.
- `total_num_virtual_calls` and `total_num_verified_vcalls` provide useful runtime instrumentation counters for manual debugging or dump inspection.
