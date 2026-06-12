# Research: sources/gcc/gcc/vtable-verify.h

## Purpose
`vtable-verify.h` defines the shared data model for GCC’s virtual table verification feature. It bridges the C++ front end, which gathers class hierarchy and vtable metadata, and the middle-end pass, which injects runtime verification calls.

## Important APIs/data structures
- Global declarations:
  - `extern tree verify_vtbl_ptr_fndecl`
  - `extern unsigned num_vtable_map_nodes`
  - `extern int total_num_virtual_calls`
  - `extern int total_num_verified_vcalls`
  - `extern bool vtv_debug`
  - `extern vec<vtbl_map_node *> vtbl_map_nodes_vec`
  - `extern vec<tree, va_gc> *vtbl_mangled_name_types`
  - `extern vec<tree, va_gc> *vtbl_mangled_name_ids`
- `struct vtable_registration`
  - `tree vtable_decl`
  - `vec<unsigned> offsets`
- `struct registration_hasher`
  - hasher/equality for per-node registration tables.
- `struct vtv_graph_node`
  - models class hierarchy closure with `parents`, `children`, `descendants`, and `num_processed_children`.
- `struct vtbl_map_node`
  - `tree vtbl_map_decl`
  - `tree class_name`
  - `vtv_graph_node *class_info`
  - `unsigned uid`
  - linked-list fields `next`, `prev`
  - `register_table_type *registered`
  - `bool is_used`
- Lookup/update functions:
  - `vtbl_register_mangled_name`
  - `vtbl_map_get_node`
  - `find_or_create_vtbl_map_node`
  - `vtbl_map_node_class_insert`
  - `vtbl_map_node_registration_find`
  - `vtbl_map_node_registration_insert`

## Control flow
- The header itself is declarative, but its comments define the operational flow:
  - every virtual class gets a vtable-map variable;
  - each vtable-map variable has a `vtbl_map_node`;
  - each node owns both hierarchy information (`vtv_graph_node`) and a registration set of valid vtable pointers (`registered`);
  - node ids are used both for vector indexing and bitmap-based descendant sets.
- Anonymous namespace handling is modeled through twin vectors that associate a type with a substitute mangled name.

## Dependencies
- Direct dependency on `sbitmap.h` for descendant bitmaps.
- Indirectly depends on GCC tree, vector, and hash-table infrastructure through the exposed field types and typedefs.

## Integration points
- Implemented jointly by [sources/gcc/gcc/vtable-verify.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/vtable-verify.cc) and C++ front-end code mentioned in comments.
- Runtime verification injection depends on `verify_vtbl_ptr_fndecl` being initialized outside this header’s implementation unit.
- The graph and uid design is tailored to bitmap-based whole-hierarchy reasoning elsewhere in the vtable verification feature.

## Risks
- The structures are tightly coupled to external initialization order; many fields are nullable and require disciplined population by the front end before the pass runs.
- `class_name`-based hashing assumes mangled-name uniqueness, with special-case handling for anonymous types.
- `next`/`prev` exist in the node type but are not explained in depth here, so other parts of the feature may impose additional list invariants not visible in this file.

## Test/build signals
- No tests are declared here.
- The extensive comments are a strong maintenance signal: the data structure contracts are nontrivial and are meant to be stable across front-end/middle-end boundaries.
