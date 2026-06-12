# Research: sources/gcc/gcc/varpool.cc

## Purpose
`varpool.cc` implements GCC's variable-side symbol-table logic. It owns `varpool_node` lifecycle, insertion/removal hooks, constructor availability queries for constant folding, LTO constructor reloading, alias handling, pruning of unreferenced variables, and final object emission for global/static variables.

## Important APIs/Data Structures
- `tls_model_names[]`: string table for diagnostic/debug dumping of TLS modes.
- `varpool_node_hook_list`: singly linked list used by `symbol_table` to notify clients about varpool insertion/removal events.
- Hook management on `symbol_table`: `add_varpool_removal_hook`, `remove_varpool_removal_hook`, `call_varpool_removal_hooks`, and insertion counterparts.
- Node lifecycle APIs:
  - `varpool_node::create_empty`, `get_create`, `add`, `remove`, `remove_initializer`
  - `get_for_asmname`, `get_constructor`, `analyze`, `assemble_decl`, `assemble_aliases`
  - `create_alias`, `create_extra_name_alias`
- Folding/availability APIs:
  - `ctor_useable_for_folding_p`
  - free function `ctor_for_folding`
  - `get_availability`
- Global output/pruning:
  - `symbol_table::remove_unreferenced_decls`
  - `varpool_node::finalize_named_section_flags`
  - `symbol_table::output_variables`

## Control Flow
1. Creation starts in `varpool_node::get_create`, which validates `VAR_P`, allocates a GC node, annotates OpenMP/OpenACC offloadability from attributes, and registers the symbol.
2. `varpool_node::add` finalizes the declaration, fires insertion hooks, and records visibility/no-reorder metadata.
3. `analyze` computes variable alignment, resolves aliases, and records references from initializers. This is the point where the node becomes part of reachability analysis.
4. Constant-folding queries go through `ctor_useable_for_folding_p` and `ctor_for_folding`. These functions reject volatile, replaceable, TU-locality-sensitive, and non-readonly cases, and in LTO mode may lazily load constructors from serialized sections via `get_constructor`.
5. Before output, `symbol_table::remove_unreferenced_decls` rebuilds a worklist of trivially needed variables, walks comdat peers and initializer references, and either removes whole nodes or strips initializers from externally referenced but otherwise removable variables.
6. `output_variables` then finalizes named-section flags, emits defined variables through `assemble_decl`, and emits undefined declarations through `assemble_undefined_decl`.
7. `assemble_decl` suppresses aliases, constant-pool entries already emitted, value-expr pseudo-variables, and hard-register vars; otherwise it materializes the constructor, calls `assemble_variable`, recursively emits aliases, and notifies late debug hooks.

## Dependencies
- Core GCC subsystems: `tree`, `gimple`, `cgraph`, `lto-streamer`, `output`, `debug`, `attribs`, `tree-pass`, `context`, and `stringpool`.
- `varasm.h` is central for `decl_replaceable_p` and object emission behavior.
- Uses target/offloading state (`target.h`, `omp-offload.h`) and global compiler context flags such as `flag_openmp`, `flag_openacc`, `semantic_interposition`, and `in_lto_p`.

## Integration Points
- LTO: `get_constructor` loads serialized constructors from LTO sections and frees section/decl-state resources afterward.
- Constant folding: `ctor_for_folding` exposes varpool knowledge to folding code that needs authoritative answers about global initial values.
- Debug output: `assemble_decl` calls `debug_hooks->late_global_decl`.
- Symbol table and IPA: removal/insertion hooks let external passes track varpool changes; availability and alias logic interact with comdat groups and semantic interposition.
- Offloading: `get_create` collects `omp declare target` globals into `offload_vars` and toggles `g->have_offload`.

## Risks
- `remove_unreferenced_decls` mixes reachability, comdat propagation, alias following, and initializer stripping; mistakes here can silently drop needed objects or keep dead ones.
- Folding legality is subtle. `ctor_useable_for_folding_p` must preserve language/linker semantics for weak aliases, virtual tables, interposition, and partition boundaries.
- LTO constructor reload depends on consistent section naming, order accounting, and decl-state compression metadata; mismatches escalate to fatal errors.
- `assemble_decl` assumes value-expr pseudo-vars should not normally exist in varpool, with a target-TLS exception noted in comments; that is an acknowledged fragile area.

## Test/Build Signals
- No local selftests are defined in this file.
- Build/runtime signals come from successful LTO streaming, alias emission, constant-folding correctness, and final object/debug generation.
- The presence of `dump`/`debug_varpool` support indicates this file is designed for manual inspection during GCC checking/debug builds.

