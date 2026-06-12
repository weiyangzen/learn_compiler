# Research: sources/gcc/gcc/c/c-tree.h

## Purpose
`c-tree.h` is the main C-frontend interface header for parsing, declaration handling, and type checking data in GCC. It collects C-specific tree/declaration/type flag macros, parser-produced structures such as expressions, declarators, declaration specifiers, parameters, and enum state, and a broad set of cross-module function declarations from the C frontend implementation files. In practice, this header defines the shared language contract between parsing, semantic analysis, diagnostics, OpenMP handling, initialization processing, and C-specific tree construction.

## Important APIs and Data Structures
The file begins by defining a large set of C-language overlays on generic GCC trees and decls. Examples include `C_TYPE_FIELDS_READONLY`, `C_TYPE_BEING_DEFINED`, `C_DECL_IMPLICIT`, `C_DECL_THREADPRIVATE_P`, `C_DECL_DECLARED_CONSTEXPR`, `TYPE_ACTUAL_ARG_TYPES`, `CONSTRUCTOR_NON_CONST`, and `SAVE_EXPR_FOLDED_P`. These macros encode C-frontend meaning into generic `TREE_LANG_FLAG_*`, `DECL_LANG_FLAG_*`, and `TYPE_LANG_SLOT_*` storage, so they are foundational data accessors rather than convenience wrappers.

`struct c_expr` is the parser/type-checker expression carrier. It stores the semantic `tree` value plus parser-relevant metadata that generic trees may lose or fold away: `original_code`, `original_type`, explicit `source_range`, and a `m_decimal` bit. Its helpers `get_start`, `get_finish`, `get_location`, and `set_error` show that it exists to preserve source fidelity and original-expression intent for diagnostics and semantic checks.

Type/declaration-specifier modeling is handled by:
- `enum c_typespec_kind`, `enum c_storage_class`, `enum c_typespec_keyword`, `enum c_declspec_word`, and `enum c_declspec_il`.
- `struct c_typespec`, which packages a parsed type specifier plus any pre-type expression needed for `typeof`.
- `struct c_declspecs`, which accumulates the full declaration-specifier state, including locations, chosen type, typedef-derived attributes, prefix/postfix attributes, special `__GIMPLE`/`__RTL` data, alignment, storage class, address space, and many boolean feature bits.

Declarator and parameter modeling is handled by:
- `enum c_declarator_kind`
- `struct c_arg_tag`
- `struct c_arg_info`
- `struct c_declarator`
- `struct c_type_name`
- `struct c_parm`

These structures encode the nested shape of C declarators, function parameter metadata, array qualifiers/static-ness, pointer qualifiers, nested attributes, and type-name syntax.

Additional state structures include:
- `struct c_enum_contents` for enum-definition progress,
- `enum c_inline_static_type` for inline/static usage classification,
- `struct maybe_used_decl` for tracking uses inside `sizeof`, `typeof`, `countof`, and `_Generic`.

The function declarations are extensive. Major API families include:
- Declaration/scope management: `pushdecl`, `push_scope`, `pop_scope`, `start_decl`, `finish_decl`, `start_function`, `finish_function`, `start_struct`, `finish_struct`, `start_enum`, `finish_enum`, `xref_tag`, `parser_xref_tag`.
- Declarator/specifier builders: `build_arg_info`, `build_array_declarator`, `build_function_declarator`, `build_id_declarator`, `make_pointer_declarator`, `build_null_declspecs`, `declspecs_add_*`, `finish_declspecs`, `build_c_parm`.
- Type checking/conversion: `require_complete_type`, `comptypes*`, `c_type_promotes_to`, `default_function_array_conversion`, `convert_lvalue_to_rvalue`, `composite_type`, `c_types_compatible_p`, `c_build_*type`.
- Expression/statement construction: `parser_build_unary_op`, `parser_build_binary_op`, `build_conditional_expr`, `build_compound_expr`, `c_cast_expr`, `c_begin_compound_stmt`, `c_finish_if_stmt`, `c_finish_loop`, `c_finish_return`, `c_finish_goto_*`, `c_build_function_call_vec`.
- Initialization handling: `start_init`, `finish_init`, `push_init_level`, `pop_init_level`, `process_init_element`, `build_compound_literal`.
- OpenMP/OpenACC/transactional support: `c_finish_omp_*`, `c_begin_omp_*`, `c_omp_*`, `c_finish_oacc_*`, `c_finish_transaction`.
- Diagnostics/helpers: `pedwarn_c90/c99/c11/c23`, `add_note_about_new_keyword`, `set_c_expr_source_range`, `c_get_sarif_source_language`.

The inline helpers `c_type_variably_modified_p` and `c_type_unspecified_p` are especially substantive. `c_type_variably_modified_p` recursively inspects structural types when the cached flag may not yet be set and memoizes the result back into the type flag; `c_type_unspecified_p` recognizes a specific internal array-type encoding for unspecified-size cases.

## Control Flow
This header sketches the entire C frontend semantic pipeline. Parsing builds `c_declspecs`, `c_declarator`, `c_type_name`, `c_parm`, and `c_expr` objects. Declaration entry points such as `start_decl`, `start_function`, `start_struct`, and `start_enum` initiate semantic contexts, while matching `finish_*` functions finalize tree nodes and scope effects.

Control flow is highly stateful. Global or external state variables such as `in_statement`, `switch_statement_break_seen_p`, `in_alignof`, `in_sizeof`, `in_countof`, `in_typeof`, `in_generic`, `c_in_omp_for`, `c_omp_array_section_p`, `c_switch_stack`, and the `current_function_returns_*` flags show that semantic routines depend on ambient parsing/type-checking context rather than purely local arguments.

Several structures capture delayed or conditional work:
- `c_arg_info::pending_sizes` defers VLA side effects for function definitions.
- `c_typespec::expr` carries pre-type expressions that must be evaluated for `typeof`.
- `maybe_used_decl` supports temporary tracking of declarations that may or may not count as real uses depending on enclosing contexts like `sizeof`.
- `c_type_variably_modified_p` handles the late-completion case for incomplete structs/unions by revisiting structure-equality types and caching results.

The header also shows a two-phase treatment of declaration specifiers: parser routines populate `c_declspecs`, then helper functions such as `declspecs_add_*` and `finish_declspecs` normalize and validate them before later declaration/type construction consumes them.

## Dependencies
Direct includes are `c-family/c-common.h` and `diagnostic.h`, which supply core GCC frontend types, tree machinery, diagnostics types, and utility definitions. Nearly every declaration depends on GCC's `tree` system, source locations, `vec`, `obstack`, `profile_count`, `machine_mode`, `alias_set_type`, and diagnostics infrastructure.

The file is also a nexus for many implementation units, called out explicitly in section comments: `c-parser.cc`, `c-aux-info.cc`, `c-decl.cc`, `c-objc-common.cc`, `c-typeck.cc`, `c-errors.cc`, and `c-fold.cc`. The declarations make this header dependent on those modules' implementations remaining consistent with the exposed contracts and shared state variables.

Language-feature dependencies are visible as well: Objective-C hooks, OpenMP/OpenACC support, GNU `__GIMPLE`/`__RTL` internal-language handling, C23 features such as deduced `auto` and underspecified object definitions, and diagnostic modes for C90 through C23.

## Integration Points
`c-tree.h` is the integration hub for the C frontend.
- Parser integration: parser entry points and parser-built structs tie directly into semantic builders and declaration processors.
- Declaration and scope integration: `pushdecl`, tag handling, parameter handling, label lookup/definition, and scope push/pop connect parsing to symbol tables and binding management.
- Type system integration: comparison, promotion, construction, completeness checking, and canonicalization functions connect C syntax to GCC tree types.
- Diagnostics integration: location-rich `c_expr`, versioned `pedwarn_*` APIs, and SARIF support connect semantic decisions to user-facing reporting.
- Optimization and IR integration: `__GIMPLE`/`__RTL` fields in `c_declspecs`, built-in function declarations, and alias/DWARF hooks connect the frontend to internal IR and debug-info subsystems.
- Parallel language-feature integration: OpenMP/OpenACC clauses and mappers, transaction statements, and ObjC truth-value conversions show the C frontend is the attachment point for several extended dialect features.

The binding oracle is a notable integration seam. `c_binding_oracle` allows an external callback to lazily synthesize symbol/tag/label bindings on demand, which means name lookup can be extended without modifying every caller.

## Risks
The biggest risk is semantic coupling through flag macros. Many independent frontend concepts are multiplexed onto generic tree/decl/type language flags and slots. If any module reuses or misreads a flag, bugs will manifest as silent semantic corruption rather than type errors.

Statefulness is another major risk. External variables such as `in_sizeof`, `in_typeof`, `in_statement`, and `current_function_returns_*` mean correctness depends on balanced entry/exit discipline across many functions. Missed resets or mismatched push/pop operations could contaminate later parsing or diagnostics.

`struct c_declspecs` is particularly risk-prone because it aggregates many orthogonal concerns: storage class, keyword types, typedef provenance, attributes, alignment, address spaces, C23 features, and internal-language modes. Inconsistent population or finishing of this structure would lead to subtle declaration bugs.

The inline `c_type_variably_modified_p` function shows a cache-invalidation hazard. It may need to recompute variably-modified status after incomplete types are completed later, so any code assuming the cached flag is always authoritative could be wrong.

Integration breadth also raises maintenance risk. This single header ties together parser, declaration, type-checking, diagnostics, OpenMP/OpenACC, ObjC, and internal IR entry points, so signature or invariant changes can have wide downstream effects.

## Test/Build Signals
This file exposes several concrete build/test signals:
- `#if CHECKING_P` declares `selftest::run_c_tests`, indicating an internal selftest hook exists for C frontend checking builds.
- The large extern surface means successful compilation is itself a contract check across many C frontend translation units.
- Inline helpers like `c_type_variably_modified_p` and `c_type_unspecified_p` should be exercised by tests involving incomplete structs, VLA propagation, and unspecified array forms.
- Parser/semantic regression tests should cover declaration-specifier combinations, typedef/typeof interactions, enum underlying-type syntax, array parameter qualifiers, compound literals, initializer nesting, goto/label handling, and the `current_function_returns_*` tracking behavior.
- Feature-specific suites should stress OpenMP/OpenACC clauses, ObjC truth-value conversion, built-ins, C23 `auto`/`constexpr`/underspecified objects, and versioned diagnostics through `pedwarn_c90`, `pedwarn_c99`, `pedwarn_c11`, and `pedwarn_c23`.
