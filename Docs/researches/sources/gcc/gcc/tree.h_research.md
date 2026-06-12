# Research: sources/gcc/gcc/tree.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_865fe1bd5543_0001: lines 1-6587
- chunk_aeb9ec8ec68b_0002: lines 6588-7216

## Synthesized Findings

### chunk_865fe1bd5543_0001 lines 1-6587

# Chunk Research: chunk_865fe1bd5543_0001

Source path: `sources/gcc/gcc/tree.h`
Line range: 1-6587

## Scope and Role

This chunk covers the first 6,587 lines of GCC's central `tree` interface header. It defines the public accessor macro layer for almost every `tree` node family, the checked-access machinery used when `ENABLE_TREE_CHECKING` is enabled, global tree-node aliases, node/type/declaration construction prototypes, many tree predicates and traversal helpers, builtin-function lookup helpers, hash traits for tree maps, call and function argument iterators, and the opening of the `wi` tree-to-wide-int adapter API.

The file is a header, so most visible behavior is encoded as macros, inline functions, exported declarations, and layout contracts against structures from `tree-core.h`. This chunk does not implement most extern functions; it defines the API surface and invariants that front ends, the middle end, optimizers, debug info, OpenMP/OpenACC lowering, alias analysis, and RTL expansion rely on.

The requested line range ends inside the comment for `wi::to_widest`; the actual inline definitions of the wide-int conversion helpers continue after line 6587.

## Visible APIs and Entry Points

- Combined function helpers: `as_combined_fn`, `builtin_fn_p`, `internal_fn_p`, `as_builtin_fn`, `as_internal_fn`, and `code_helper` encode either a `tree_code` or `combined_fn` in one integer-valued wrapper.
- Tree code and class accessors: `TREE_CODE`, `TREE_SET_CODE`, `TREE_CODE_CLASS`, `TREE_CODE_LENGTH`, `TREE_CODE_CLASS_STRING`, plus predicates for exceptional, constant, type, declaration, reference, comparison, unary, binary, statement, variable-length-expression, and general expression classes.
- Checked access layer: `TREE_CHECK*`, `TREE_NOT_CHECK*`, `TREE_CLASS_CHECK`, `TREE_RANGE_CHECK`, `CONTAINS_STRUCT_CHECK`, `EXPR_CHECK`, `NON_TYPE_CHECK`, `ANY_INTEGRAL_TYPE_CHECK`, `TREE_OPERAND_CHECK`, `TREE_VEC_ELT_CHECK`, and OMP clause checks map to inline validators in checking builds and direct field access otherwise.
- Core node fields: `TREE_CHAIN`, `TREE_TYPE`, `TREE_BLOCK`, `TREE_ADDRESSABLE`, `TREE_STATIC`, `TREE_PUBLIC`, `TREE_SIDE_EFFECTS`, `TREE_THIS_VOLATILE`, `TREE_READONLY`, `TREE_CONSTANT`, `TREE_USED`, `TREE_NOTHROW`, `TREE_NO_WARNING`, `TREE_PRIVATE`, `TREE_PROTECTED`, language flags, overflow flags, address-space/saturating/packed flags, and many overloaded base bits.
- Type predicates and accessors: `VECTOR_TYPE_P`, `INTEGRAL_TYPE_P`, `ANY_INTEGRAL_TYPE_P`, `FLOAT_TYPE_P`, `AGGREGATE_TYPE_P`, `POINTER_TYPE_P`, `COMPLETE_TYPE_P`, `TYPE_UID`, `TYPE_SIZE`, `TYPE_SIZE_UNIT`, `TYPE_MODE`, `TYPE_PRECISION`, `TYPE_CANONICAL`, `TYPE_ALIAS_SET`, `TYPE_ALIGN`, `TYPE_QUALS`, `TYPE_MAIN_VARIANT`, `TYPE_FIELDS`, `TYPE_ARG_TYPES`, `TYPE_MIN_VALUE`, `TYPE_MAX_VALUE`, `TYPE_BINFO`, and many type attribute flags.
- Constant and aggregate accessors: `TREE_INT_CST_*`, `POLY_INT_CST_*`, `TREE_REAL_CST`, `TREE_FIXED_CST`, `TREE_STRING_*`, `RAW_DATA_*`, `TREE_REALPART`, `TREE_IMAGPART`, `VECTOR_CST_*`, `CONSTRUCTOR_*`, constructor iteration macros, `TREE_CLOBBER_P`, and `CLOBBER_KIND`.
- Expression and statement accessors: `TREE_OPERAND`, `TREE_OPERAND_LENGTH`, source-location macros, `DECL_EXPR_DECL`, component/reference accessors, `CASE_*`, `GOTO_DESTINATION`, `ASM_*`, `COND_EXPR_*`, `CHREC_*`, exception expression fields, `OBJ_TYPE_REF_*`, `CALL_EXPR_*`, and transactional-memory fields.
- OpenMP/OpenACC API: a large accessor block for directive bodies, clauses, loop fields, combined-construct flags, atomic memory-order flags, mapper/metadirective fields, reduction/linear/map/private/firstprivate/lastprivate/defaultmap/schedule/order/tile clauses, iterator clauses, and runtime/lowering-only flags.
- SSA and block accessors: `SSA_NAME_*`, `SET_SSA_NAME_VAR_OR_IDENTIFIER`, `OMP_CLAUSE_*` primitive accessors, `BLOCK_VARS`, `BLOCK_SUBBLOCKS`, `BLOCK_SUPERCONTEXT`, `BLOCK_ABSTRACT_ORIGIN`, block fragment/source-location fields, and block cold/range flags.
- Declaration accessors: `DECL_CHAIN`, `DECL_NAME`, `DECL_UID`, `DECL_SOURCE_LOCATION`, `DECL_CONTEXT`, `DECL_ABSTRACT_ORIGIN`, `DECL_ATTRIBUTES`, `DECL_INITIAL`, `DECL_SIZE`, `DECL_ALIGN`, `DECL_MODE`, `DECL_RTL`, `DECL_FIELD_*`, `DECL_ARG_TYPE`, visibility/TLS/comdat/section flags, debug expression/priority lookups, function declaration flags, builtin function code helpers, translation-unit fields, type/imported/namelist decl fields, and statement-list fields.
- Node checking inlines: `tree_check`, `tree_not_check`, `tree_check2` through `tree_check6`, matching `const_tree` overloads, OMP clause validators, range/class validators, vector/operand/index validators, and `tree_operand_length`.
- Vector and builtin inlines: `TYPE_VECTOR_SUBPARTS`, `SET_TYPE_VECTOR_SUBPARTS`, `valid_vector_subparts_p`, `DECL_FUNCTION_CODE`, `DECL_MD_FUNCTION_CODE`, `DECL_FE_FUNCTION_CODE`, `set_decl_built_in_function`, `copy_decl_built_in_function`, `location_wrapper_p`, and `tree_strip_any_location_wrapper`.
- Global tree aliases: `global_trees[...]` and `integer_types[...]` are exposed as named nodes such as `error_mark_node`, integer/floating/fixed-point type nodes, `void_type_node`, `ptr_type_node`, `size_type_node`, boolean nodes, optimization/target option nodes, pragma nodes, and scalar evolution sentinels.
- Allocation and builders: `tree_size`, `tree_code_size`, `allocate_decl_uid`, `make_node`, `copy_node`, `copy_list`, `make_tree_vec`, `grow_tree_vec`, `build0` through `build5`, `build*_loc`, integer/real/complex/vector/constructor/string/tree-list/decl/block/OMP/call builders, and type builders for pointers, references, vectors, arrays, functions, methods, offsets, ranges, complex types, qualified variants, aligned/distinct copies, and canonicalized types.
- Predicate and analysis APIs: integer/real/fixed zero/one/minus-one/pow2 predicates, initializer zero checks, vector uniform checks, `staticp`, `save_expr`, invariant checks, placeholder detection/substitution, `handled_component_p`, reverse-storage-order helpers, scope/context lookup, function/call argument iterators, operation commutativity/overflow predicates, conversion stripping, type compatibility, ODR helpers, flexible array/component sizing, and tree walking.
- Hash and map traits: `tree_decl_map_cache_hasher`, `tree_vec_map_cache_hasher`, `tree_decl_hash`, `tree_type_hash`, `tree_ssa_name_hash`, `tree_hash`, `tree_cache_map`, `decl_tree_cache_map`, `type_tree_cache_map`, and `decl_tree_map`.
- Builtin state helpers: `BUILTIN_VALID_P`, `BUILTIN_ASM_NAME_PTR`, `builtin_decl_explicit`, `builtin_decl_implicit`, `set_builtin_decl`, builtin implicit/declared flag setters and predicates, `builtin_decl_unreachable`, and `build_builtin_unreachable`.
- Function-option helpers: `maybe_special_function_p`, `is_global_var`, `may_be_aliased`, `opts_for_fn`, `target_opts_for_fn`, and `opt_for_fn`.
- Wide-int adapter opening: `wi::unextended_tree`, `wi::extended_tree<N>`, their `int_traits`, typedefs for tree-to-wide and tree-to-poly-wide reference views, declarations for `to_widest`, `to_offset`, `to_wide`, `to_poly_widest`, `to_poly_offset`, `to_poly_wide`, and `widest2_int_cst`.

## Core State and Data Layout

- `tree` nodes are discriminated by `base.code`; `TREE_CODE_CLASS` and `tree_contains_struct` define which layout fragments are valid for each code. The macros assume the layout unions and bitfields from `tree-core.h`.
- Most semantic state is stored in reused bitfields on `tree_base`, `tree_common`, `tree_typed`, `tree_type_common`, `tree_decl_common`, and specialized node structs. A single bit often has different meanings for different node codes; correctness depends on using the accessor that matches the current `TREE_CODE`.
- Chaining is pervasive. `TREE_CHAIN` links declaration lists, `TREE_LIST` chains, type debugger chains, OMP clauses, and other sequences. Several APIs represent ordered lists as `TREE_LIST` nodes with `TREE_PURPOSE` and `TREE_VALUE`.
- Expression operands live in `exp.operands[]`; ordinary expressions use fixed lengths from `TREE_CODE_LENGTH`, while `tcc_vl_exp` nodes such as `CALL_EXPR` store operand count in operand 0 and place call arguments after three fixed operands.
- Constants use specialized storage: integer constants have variable-length `HOST_WIDE_INT` arrays with unextended and sign-extended lengths, vector constants encode repeated/stepped patterns rather than always storing all elements, and poly-int constants only exist on targets with variable-sized modes.
- Types carry identity, canonicality, mode, precision, size, alignment, aliasing, qualifiers, variants, fields/values/argument lists, language-specific payloads, and type-specific overloads of `values`, `minval`, and `maxval`.
- Declarations carry source identity, context, size/alignment/mode, attributes, RTL lazily generated state, visibility/linkage/TLS/comdat state, debug-expression side tables, initialization/finalization priorities, and specialized per-kind fields for fields, labels, parameters, variables, functions, type declarations, imported declarations, and translation units.
- Blocks model lexical scopes and debug ranges. They store local variables, subblocks, supercontext, abstract origin, DIE/debug fields, source locations, and fragment metadata for discontiguous ranges.
- OMP clauses are a tree family with a separate `omp_clause.code`, operand array sized by `omp_clause_num_ops`, source location, subcode unions, and many overloaded flag bits used by front ends, gimplification, lowering, and runtime mapping decisions.
- Builtin declarations are stored in `builtin_info[fncode]`, with explicit declaration, implicit availability, and user-declared state tracked separately.
- Global tree nodes are process-wide singletons indexed by `tree_index` values and surfaced through macros. Many APIs assume these are initialized by `init_ttree`, `build_common_tree_nodes`, and `build_common_builtin_nodes`.
- Hash maps and cache traits cooperate with GCC garbage collection. Cache traits deliberately avoid marking keys unless already marked, while decl/type/SSA hashers use stable IDs where available.

## Control Flow and Access Patterns

- Most callers access tree state through macros. In checking builds, the macro first validates the node code, class, structure membership, or operand bounds, then returns a field lvalue. In non-checking builds, the same macro becomes direct field access.
- Type/class predicates usually branch on `TREE_CODE` or `TREE_CODE_CLASS`. Many macro comments require code-order assumptions, especially for range checks and OpenMP clause ranges, so tree-code enum ordering is part of the implicit contract.
- Location handling uses `EXPR_LOCATION`, `SET_EXPR_LOCATION`, source ranges, and location wrapper nodes. `auto_suppress_location_wrappers` increments global `suppress_location_wrappers` in RAII style; `tree_strip_any_location_wrapper` removes a single marked `NON_LVALUE_EXPR` or `VIEW_CONVERT_EXPR`.
- Vector type subpart encoding packs a power-of-two coefficient, and for two-coefficient poly-int targets an optional equal second coefficient, into the type precision field. `valid_vector_subparts_p` and `SET_TYPE_VECTOR_SUBPARTS` enforce the encoding restrictions.
- Declaration RTL is lazy: `DECL_RTL` calls `make_decl_rtl` if the field is empty; `DECL_RTL_IF_SET` and `DECL_RTL_KNOWN_SET` expose non-lazy and asserted access paths.
- Function declaration built-in classification is guarded by built-in class. `DECL_FUNCTION_CODE`, `DECL_MD_FUNCTION_CODE`, and `DECL_FE_FUNCTION_CODE` assert the expected class before interpreting `function_code`.
- Builders generally allocate nodes through `make_node`/`build*`, then initialize operands, type, source location, flags, or side tables. `_loc` wrappers call the non-location builder and set `EXPR_LOCATION` when the result can carry a location.
- Call expression iteration initializes an iterator with the variable operand count and advances over `CALL_EXPR_ARG`. Function type argument iteration walks the `TYPE_ARG_TYPES` tree-list chain.
- Placeholder utilities short-circuit on null or constant expressions before invoking recursive tree walks. This is a repeated pattern in macros like `CONTAINS_PLACEHOLDER_P`, `FIND_PLACEHOLDER_IN_EXPR`, and substitution wrappers.
- Builtin lookup validates the enum range, then returns explicit or implicit decls depending on `builtin_info[fncode]` flags. `set_builtin_decl` resets `declared_p` when assigning a new declaration.
- Alias and global-variable helpers combine storage class, visibility, addressability, constness, readonly state, and decl-specific nonalias bits to decide whether memory can be aliased.
- Wide-int adapters are designed as lightweight reference views over `INTEGER_CST` storage, with precision and sign-extension policy selected by the wrapper type. The definitions that actually read lengths and values are beyond the requested cutoff.

## Dependencies

- Direct includes are `tree-core.h`, `options.h`, and `vec.h`; the chunk also includes generated/derived `tree-check.h` after defining the low-level checking macros it depends on.
- The accessor layer depends on declarations and enums from `tree-core.h`: `tree`, `const_tree`, `tree_code`, `tree_code_class`, `tree_node_structure_enum`, `built_in_function`, `internal_fn`, `combined_fn`, `built_in_class`, `function_decl_type`, `omp_clause_code`, `gomp_map_kind`, `tls_model`, `constructor_elt`, `tree_index`, and many node structures.
- Many macros depend on target and machine abstractions: `machine_mode`, scalar mode casts, `TYPE_MODE`, `GET_MODE_PRECISION`, `GET_MODE_IBIT`, `GET_MODE_FBIT`, `BITS_PER_UNIT`, `word_mode`, vector/polynomial integer types, and address-space qualifiers.
- Several predicates depend on global compiler flags from options state, including `flag_wrapv`, `flag_wrapv_pointer`, `flag_trapv`, `flag_sanitize`, `flag_var_tracking_assignments`, and `debug_nonbind_markers_p`.
- Location and diagnostics APIs depend on `location_t`, `source_range`, `input_location`, `UNKNOWN_LOCATION`, `LOCATION_*`, protected location setters, warning suppression code that appears after this range, and option codes from `options.h`.
- Side-table accessors depend on external implementations in `tree.cc` or related files: value/debug expression maps, comdat groups, section names, TLS model lookup, init/fini priorities, assembler names, decl RTL creation, builtin-info storage, and global tree initialization.
- OpenMP/OpenACC accessors depend on OMP tree codes and clause code ordering from GCC's tree definition files and on `omp_clause_num_ops` for bounds checking.
- Hash traits and cache maps depend on GCC's `hash_map`, `ggc_ptr_hash`, `ggc_cache_ptr_hash`, `simple_cache_map_traits`, `simple_hashmap_traits`, `ggc_marked_p`, and GC marking behavior.
- Wide-int wrappers depend on `wide-int.h` concepts such as `wi::int_traits`, `generic_wide_int`, `wide_int_ref_storage`, `poly_int`, precision categories, `WIDEST_INT_MAX_PRECISION`, and `ADDR_MAX_PRECISION`.

## Risks and Invariants

- The primary risk is bitfield overloading. The same physical flag is reused for unrelated meanings across node kinds, for example call, label, type, decl, and OMP clause state. Using a generic accessor on the wrong tree code can silently corrupt unrelated semantics when checking is disabled.
- Checking and non-checking builds have different failure modes. Checking builds abort on bad code/class/range/operand access; release-style builds directly index fields and can miscompile or corrupt memory if the caller violates the macro contract.
- Many macros evaluate arguments more than once or return lvalues into node storage. Callers must avoid side-effecting expressions as macro arguments unless the macro is known safe.
- `TYPE_PRECISION` intentionally rejects vector types and `TYPE_VECTOR_SUBPARTS` reuses the precision field for encoded vector length. Treating vector precision like scalar precision is wrong.
- `TYPE_CANONICAL` is a middle-end and alias-analysis contract. Setting it to null forces structural equality; setting it incorrectly can break type compatibility, TBAA, or LTO canonical merging.
- The `type_non_common.values/minval/maxval` fields are heavily overloaded by type kind. Comments explicitly warn that front ends also overload them; accessing the wrong macro for a type code risks semantic confusion.
- `DECL_RTL` has side effects because it may build RTL. Code that only wants to test whether RTL exists must use `DECL_RTL_SET_P` or `DECL_RTL_IF_SET`.
- OpenMP/OpenACC clause flags are dense and stage-specific. Some flags are frontend annotations, others are lowering-only or runtime-mapping hints. Reusing a flag without checking the clause code can collide with another clause's meaning.
- `CALL_EXPR` operand layout is special: operand 0 is the encoded length, operand 1 is the callee, operand 2 is the static chain, and user arguments begin at operand 3. Raw `TREE_OPERAND` indexing around calls is easy to get wrong.
- Vector constants can be encoded by patterns. Code that assumes `VECTOR_CST_ENCODED_ELTS` has one entry per logical vector lane must instead use `VECTOR_CST_ELT` or understand `VECTOR_CST_NPATTERNS` and `VECTOR_CST_NELTS_PER_PATTERN`.
- Global tree-node macros require initialization order. Using `global_trees` aliases before `build_common_tree_nodes`/`build_common_builtin_nodes` can observe null or incomplete nodes.
- Builtin decl helpers assert a valid `built_in_function` range. `BUILTIN_NONE` and `END_BUILTINS` are excluded by `BUILTIN_VALID_P`.
- Hashers using `DECL_UID`, `TYPE_UID`, or `SSA_NAME_VERSION` assume those IDs are initialized and stable for the intended map lifetime. Pointer-hash traits are unsuitable for PCH-persisted maps unless explicitly documented.
- `may_be_aliased` is a conservative helper tied to storage/linkage flags and aliasing annotations. Changing any contributing flag's meaning can affect alias analysis and optimization legality.

## Unresolved Cross-Chunk References

- Lines 6577-6587 begin the documentation for `wi::to_widest`; the implementation and the rest of the wide-int/poly-wide-int conversion helpers are after the requested line range.
- Warning suppression APIs, target clone/version helpers, `op_location_t`, `builtin_structptr_type`, integer-N tree globals, `get_inner_reference`, `int_bit_position`, `type_with_alias_set_p`, and unsharing helpers are also after this chunk and are not covered here except where earlier macros reference them.
- Most extern functions declared here are implemented outside this header, primarily in `tree.cc`, `builtins.cc`, `gimplify.cc`, `fold-const.cc`, alias/type compatibility code, language front ends, debug output code, and target-specific files.
- Generated tree-code/check macros and node layouts come from `tree.def`, `tree-core.h`, and `tree-check.h`; this chunk assumes their enum ordering and structure tables.
- OMP and OpenACC lowering behavior requires later implementation files to explain when each clause flag is set, rewritten, or consumed.
- The precise semantics of many language-specific flags are intentionally delegated to front ends. This chunk exposes `TREE_LANG_FLAG_*`, `TYPE_LANG_FLAG_*`, `DECL_LANG_FLAG_*`, `BINFO_FLAG_*`, and language-specific payload pointers without defining their per-language meanings.
- The actual `global_trees`, `integer_types`, `builtin_info`, `tree_contains_struct`, `tree_code_type`, `tree_code_length`, and `tree_code_class_strings` storage definitions are external to this header.


### chunk_aeb9ec8ec68b_0002 lines 6588-7216

# Chunk Research: chunk_aeb9ec8ec68b_0002

Source: `sources/gcc/gcc/tree.h`
Line range: 6588-7216

## Scope

This chunk is the closing portion of `tree.h`.  It completes the inline tree-to-wide-int adapter layer that starts earlier in the file, declares and defines small helpers for tree integer constants, type/layout predicates, built-in function classification, source/warning metadata, function multiversion attributes, and tree unsharing.  The file ends with the `GCC_TREE_H` include guard close.

## APIs

- `wi::to_widest(const_tree)`, `wi::to_offset(const_tree)`, `wi::to_wide(const_tree)`, and `wi::to_wide(const_tree, unsigned int)` expose `INTEGER_CST` trees as wide-int views or converted `wide_int` values.  `to_widest` and `to_offset` return extended tree-backed references for approximate infinite-precision or offset arithmetic; `to_wide` returns a precision-preserving `storage_ref`, and the two-argument overload extends/truncates with `TYPE_SIGN`.
- `wi::extended_tree<N>` and `wi::unextended_tree` member functions provide the `generic_wide_int` storage interface: `get_precision`, `get_val`, `get_len`, and construction from `const_tree`.
- `poly_int_cst_value`, `wi::to_poly_widest`, `wi::to_poly_offset`, and `wi::to_poly_wide` adapt either `INTEGER_CST` or `POLY_INT_CST` trees to `poly_int` wide-int references.
- `wi::ints_for<...>::zero` specializations return a tree-backed zero constant using `build_zero_cst(TREE_TYPE(x.get_tree()))`.
- `wi::fits_to_boolean_p`, `wi::fits_to_tree_p`, `wi::min_value(const_tree)`, `wi::max_value(const_tree)`, and optional `wi::from_mpz` declarations provide type-fit and range helpers for tree types.
- `tree_int_cst_lt`, `tree_int_cst_le`, and `tree_int_cst_compare` compare `INTEGER_CST` trees after sign/precision extension via `wi::to_widest`.
- Backend/front-end boundary declarations include `set_decl_rtl`, `complete_ctor_at_level_p`, `get_inner_reference`, `build_personality_function`, `set_block`, GC/PCH hooks for `tree` and `tree_raw_data`, type/argument predicates, source range setters, warning control functions, function multiversion helpers, and unsharing helpers.
- `int_bit_position` returns a `FIELD_DECL` bit offset as `HOST_WIDE_INT`.
- `type_with_alias_set_p`, `desired_pro_or_demotion_p`, and `type_has_mode_precision_p` are inline type predicates for alias analysis, promotion/demotion choices, and precision/mode consistency.
- `builtin_structptr_type` is a small descriptor with references to `tree` slots and a name string, with an extern fixed-size table `builtin_structptr_types[6]`.
- `built_in_function_equal_p`, overloaded `fndecl_built_in_p`, and `fndecl_builtin_alloc_p` provide built-in `FUNCTION_DECL` classification helpers.
- `op_location_t` packages operator location and combined expression location, while preserving implicit conversion to `location_t`.
- `no_warning` and `all_warnings` define default warning option sentinels used by warning suppression APIs.

## Control Flow

- Wide-int adapters have simple view-construction flow: scalar `INTEGER_CST` paths return `t` where the return type has a converting constructor, except `wi::to_wide(const_tree)` which explicitly builds a `wi::storage_ref` from `TREE_INT_CST_ELT`, `TREE_INT_CST_NUNITS`, and `TYPE_PRECISION`.
- `wi::extended_tree<N>::get_len` branches on the requested output precision.  `ADDR_MAX_PRECISION` uses `TREE_INT_CST_EXT_NUNITS` if it fits within `OFFSET_INT_ELTS`, otherwise falls back to `TREE_INT_CST_NUNITS`; precisions at least `WIDEST_INT_MAX_PRECISION` use the extended unit count; all other `N` values are treated as unreachable.
- Poly-int adapters branch on `POLY_INT_CST_P(t)`.  Polynomial constants allocate a local `poly_int` result and copy every coefficient with `POLY_INT_CST_COEFF`; scalar constants fall back to returning `t`.
- `wi::fits_to_tree_p` first special-cases `BOOLEAN_TYPE`, then compares the value with either its zero-extended or sign-extended form at `TYPE_PRECISION(type)`.
- Built-in predicates layer checks: base `fndecl_built_in_p` tests `DECL_BUILT_IN_CLASS != NOT_BUILT_IN`; class/name overloads refine by class and `DECL_UNCHECKED_FUNCTION_CODE` or `DECL_FUNCTION_CODE`; `fndecl_builtin_alloc_p` additionally applies `ALLOCA_FUNCTION_CODE_P`.
- `type_with_alias_set_p` rejects function/method types, accepts complete types, accepts incomplete arrays with complete element type, and rejects the rest.
- `desired_pro_or_demotion_p` allows conversions to a precision no wider than `word_mode`, otherwise only narrowing or same-precision conversions.

## State

- The wide-int adapters are mostly zero-copy views over existing tree integer storage.  Their state is the referenced `const_tree` and the underlying `TREE_INT_CST_ELT` buffer; callers must not assume independent storage.
- `wi::extended_tree<N>` stores `m_t` and asserts in checking builds that `TYPE_PRECISION(TREE_TYPE(t)) <= N`.
- Polynomial conversion functions build temporary `poly_int` objects but return const reference-like wrapper typedefs; correctness depends on the `generic_wide_int`/`poly_int` return types copying the tree-backed coefficient wrappers rather than exposing dead stack storage.
- `int_n_trees_t` contains runtime-initialized signed and unsigned type nodes, and extern arrays `int_n_enabled_p` and `int_n_trees` expose target-specific `_BitInt`/extended integer availability.
- Warning suppression state is external to this header: declarations operate on per-location or per-tree warning specs keyed by `location_t` or expression trees.  `no_warning` is a no-op option and `all_warnings` maps to `N_OPTS`.
- `op_location_t` stores two `location_t` values: `m_operator_loc` may be `UNKNOWN_LOCATION` when only the combined location is known.

## Dependencies

- Heavy dependence on earlier `tree.h` macros and types: `tree`, `const_tree`, `TREE_TYPE`, `TYPE_PRECISION`, `TYPE_SIGN`, `TYPE_UNSIGNED`, `TREE_CODE`, `BOOLEAN_TYPE`, `INTEGER_CST` storage macros, `POLY_INT_CST_P`, `POLY_INT_CST_COEFF`, `DECL_*` accessors, `COMPLETE_TYPE_P`, `TYPE_MODE`, and `EXPR_P`-related declarations.
- Wide-int and poly-int machinery comes from GCC support headers: `generic_wide_int`, `wide_int`, `wi::storage_ref`, `wide_int::from`, `known_eq`, `sext`, `zext`, `poly_int`, `poly_int_traits`, `NUM_POLY_INT_COEFFS`, `ADDR_MAX_PRECISION`, `OFFSET_INT_ELTS`, and `WIDEST_INT_MAX_PRECISION`.
- Target/machine abstractions include `HOST_WIDE_INT`, `BITS_PER_UNIT`, `LOG2_BITS_PER_UNIT`, `machine_mode`, `GET_MODE_PRECISION`, `word_mode`, `rtx`, and `NUM_INT_N_ENTS`.
- Declaration-only APIs depend on implementations in other translation units, especially `tree.cc` for function versioning and unsharing, `gcc-diagnostic-spec.cc`/warning-control code for warning specs, `expr.cc` for inner references, and generated GTY/PCH support for GC traversal.
- Function multiversion helpers depend on `string_slice`, `auto_vec`, target hooks such as `TARGET_CHECK_TARGET_CLONE_VERSION`, and target attributes `target`, `target_version`, and `target_clones`.

## Risks and Edge Cases

- `to_widest` and `to_offset` deliberately approximate infinite precision using fixed maximum precisions.  Addition/subtraction are documented as safe for realistic counts, but multiplication of the largest constants may overflow the chosen representation.
- Overflow checks after `to_widest` are relative to `widest_int`, not to the source tree type.  Callers that need typed modulo arithmetic must use `to_wide`.
- `to_offset` assumes the input tree represents an offset-sized bit/byte count.  Applying it outside the documented range risks incorrect length selection or assertion failures elsewhere.
- `wi::extended_tree<N>::get_len` has no generic fallback; unsupported `N` values reach `gcc_unreachable`.  New adapter precisions must be integrated with the existing `ADDR_MAX_PRECISION`/`WIDEST_INT_MAX_PRECISION` cases.
- `int_bit_position` converts to signed host width with `.to_shwi()`.  The comment states the result must be representable as `HOST_WIDE_INT`; callers must establish that precondition.
- `fndecl_built_in_p` helpers assume the node is a `FUNCTION_DECL`.  The unchecked code overload uses `DECL_UNCHECKED_FUNCTION_CODE`, while the variadic normal-built-in overload uses `DECL_FUNCTION_CODE`, so callers must select the overload that matches the expected built-in class.
- Boolean fit logic intentionally allows only `0` and `+1` for unsigned booleans or `0` and `-1` for signed booleans, even if a non-standard boolean type has wider precision.
- Warning suppression functions reject reserved locations in their implementations; callers passing reserved `location_t` values can trigger checking assertions.
- `op_location_t` silently converts to `location_t` using only `m_combined_loc`, so APIs accepting plain `location_t` lose operator-specific location information.

## Unresolved Cross-Chunk References

- The beginning of the `wi::to_widest` comment and the declarations of `wi::unextended_tree`, `wi::extended_tree`, type aliases such as `tree_to_widest_ref`, and `widest2_int_cst` are in the preceding chunk around lines 6478-6587.
- The macros `DECL_UNCHECKED_FUNCTION_CODE` and `ALLOCA_FUNCTION_CODE_P` are defined earlier around lines 2979-2990 and are only consumed here.
- Implementations for most extern declarations are outside this chunk, including `get_target_version`, `get_clone_versions`, `disjoint_version_decls`, `diagnose_versioned_decls`, `unshare_expr`, `unshare_expr_without_location`, and `copy_if_shared` in `tree.cc`.
- Warning spec storage and behavior for `warning_suppressed_at`, `suppress_warning_at`, `put_warning_spec_at`, and related functions are implemented outside this header, with this chunk only fixing the public contract and default arguments.
- The comment notes misplaced declarations that belong in `builtins.h`, `expr.h`, and `emit-rtl.h`; consumers should expect cross-module coupling between front ends and back-end declarations until that split is resolved.

