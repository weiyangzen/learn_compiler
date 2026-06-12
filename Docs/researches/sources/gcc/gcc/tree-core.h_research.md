# Research: sources/gcc/gcc/tree-core.h

## Purpose
`tree-core.h` defines the core layout of GCC's `tree` nodes. It is the foundational structural header for the language-independent AST/IR object model: tree codes, builtin and internal function enums, OpenMP clause enums, per-node bitfields, SSA name layout, declaration/type representations, the `tree_node` union, and several global tables shared across the compiler.

## Important APIs/data structures
- Function/call flags: `ECF_*`, `EAF_*`, `ERF_*` encode call purity, noreturn, malloc-ness, memory behavior, argument escape/read/clobber properties, and return aliasing.
- Enumerations:
  - `tree_code` from `all-tree.def`
  - `built_in_class`, `built_in_function`
  - `internal_fn`, `combined_fn`
  - `tree_code_class`
  - many OpenMP/OpenACC enums (`omp_clause_code`, `omp_clause_*_kind`, `omp_memory_order`)
  - representation enums such as `tree_node_structure_enum`, `integer_type_kind`, `size_type_kind`, `clobber_kind`, `function_decl_type`.
- `tree_base`: universal prefix for all tree nodes, containing `code`, shared flags, and a union used for specialized compact fields such as `version` for `SSA_NAME`, `chrec_var` for `POLYNOMIAL_CHREC`, vector metadata, integer-length info, and alias/dependence metadata for memory refs.
- Representation structs layered on top of `tree_base`:
  - generic: `tree_typed`, `tree_common`, `tree_exp`
  - constants: `tree_int_cst`, `tree_real_cst`, `tree_fixed_cst`, `tree_string`, `tree_raw_data`, `tree_complex`, `tree_vector`, `tree_poly_int_cst`
  - container-ish nodes: `tree_identifier`, `tree_list`, `tree_vec`, `tree_constructor`, `tree_statement_list`
  - SSA: `ssa_use_operand_t`, `tree_ssa_name`, `phi_arg_d`
  - OMP: `tree_omp_clause`
  - scoping/type/decls: `tree_block`, `tree_type_common`, `tree_type_non_common`, `tree_binfo`, `tree_decl_common`, `tree_decl_with_rtl`, `tree_decl_with_vis`, `tree_function_decl`, and related decl structs.
- Master union: `union tree_node` tags every supported concrete layout for GTY/gengtype and accessor machinery.
- Support structs: `attribute_spec`, `record_layout_info_s`, `function_args_iterator`, `tree_map*`, call-expression iterators, `builtin_info_type`, `floatn_type_info`.
- Global tables/variables:
  - `tree_contains_struct`
  - compile-time `tree_code_type[]` and `tree_code_length[]`
  - `alias_pairs`, `built_in_class_names`, `built_in_names`
  - `omp_clause_num_ops`, `omp_clause_code_name`
  - `all_translation_units`, `global_trees`, `integer_types`, `sizetype_tab`
  - `tree_node_counts`, `tree_node_sizes`, `in_gimple_form`, `builtin_info`
  - `maximum_field_alignment`, `current_function_decl`, `current_function_func_begin_label`, `floatn_nx_types`.

## Control flow
This header is almost entirely declarative. The meaningful "flow" is representational:
- `tree_code` and `tree_code_class` classify every node and determine which accessor families are valid.
- `tree_base` bitfields multiplex meanings by node kind; the large comment block documents how one physical flag is reinterpreted across decls, types, expressions, SSA names, CHRECs, labels, OMP clauses, and more.
- `union tree_node` plus `tree_contains_struct` and the inline compile-time arrays (`tree_code_type`, `tree_code_length`) let the rest of GCC dispatch from a `tree_code` to layout and operand-count expectations without virtual methods.
- GTY annotations on nearly every struct control garbage collection, PCH handling, and gengtype code generation, which is effectively part of the runtime memory-management flow for all tree nodes.

## Dependencies
- Includes `symtab.h` directly and forward-declares `function`, `real_value`, `fixed_value`, `ptr_info_def`, `die_struct`, `target_globals`, and language-specific structs.
- Pulls in generated enumerator content from `all-tree.def`, `builtins.def`, `internal-fn.def`, and `treestruct.def`.
- Uses GCC-wide scalar types and support types such as `machine_mode`, `location_t`, `alias_set_type`, `gimple`, `rtx`, `vec`, and GTY metadata.

## Integration points
- Every GCC front end and middle-end subsystem that manipulates trees depends on these layouts or on accessors built atop them.
- `tree_ssa_name` and `phi_arg_d` are the bridge between tree nodes and GIMPLE SSA infrastructure.
- `tree_base.u.chrec_var` is the storage backing `CHREC_VARIABLE`, linking this core representation directly to `tree-chrec.h`/`.cc`.
- Call flags and builtin enums are consumed by CFG cleanup, complex lowering, folding, IPA/cgraph, RTL expansion, and builtin dispatch.
- The global arrays like `global_trees`, `integer_types`, and `sizetype_tab` are central canonical-node registries used across the compiler.

## Risks
- This header is a representation contract. Field reordering, bitfield width changes, or enum drift can silently break accessor macros, GTY/gengtype expectations, PCH compatibility, or memory usage assumptions across the compiler.
- Many flags are overloaded by node kind. Misinterpreting a generic bit without proper tree-code checks is a common source of latent bugs.
- `tree_base` is size-optimized; compact-field reuse (for SSA versions, CHREC variables, OMP orders, vector metadata, alias cliques) means accidental overlap or widened fields has global consequences.
- Changes to generated enum ordering affect serialization, tables indexed by enum values, and switch logic across the codebase.

## Test/build signals
- Strong build signal: because this header sits at the bottom of the tree representation, structural mistakes typically cause widespread compile failures or GTY/gengtype breakage.
- Runtime validation is distributed: SSA walkers rely on `tree_ssa_name`, CHREC logic relies on `chrec_var`, builtin dispatch relies on `built_in_function` numbering, and OMP lowering relies on clause enum ordering and operand tables.
- The exported node statistics arrays (`tree_node_counts`, `tree_node_sizes`) indicate this header also underpins instrumentation and sanity checking of tree allocation behavior.
