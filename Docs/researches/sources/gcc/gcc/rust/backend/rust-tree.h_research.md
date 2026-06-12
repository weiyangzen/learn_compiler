# Research: sources/gcc/gcc/rust/backend/rust-tree.h

## Purpose
- Declares the Rust front end's GCC tree-layer compatibility surface. The header adapts large portions of GCC C and C++ front-end tree metadata so Rust-specific code can classify types, access language-specific fields, and call tree utility helpers without re-declaring them locally.
- Acts as a shared contract between Rust parsing/type-checking/backend code and GCC's `tree` infrastructure, especially for overload sets, declarations, class metadata, location tracking, and constexpr-related helpers.

## Important APIs/Data Structures
- Macro predicates such as `TYPE_PTR_P`, `TYPE_REF_P`, `RS_INTEGRAL_TYPE_P`, `SCALAR_TYPE_P`, `RS_DST_FLAG_P`, and `RS_CLOSURE_TYPE_P` encode common tree-kind tests used throughout lowering and semantic checks.
- Global tree indexes `c_tree_index` and `cp_tree_index`, plus `c_global_trees` and `cp_global_trees`, provide canonical built-in tree nodes shared across the front end.
- Language metadata types such as `lang_decl_base`, `lang_decl_fn`, `lang_decl_ns`, `lang_decl`, and `lang_type` attach Rust/C++-style semantic state to GCC declarations and record types.
- Scope and binding structures `cxx_binding`, `rust_cp_binding_level`, `rust_named_label_entry`, `language_function`, `rust_named_decl_hash`, and `rust_named_label_hash` capture name lookup, label reachability, and per-function parser state.
- Overload traversal helpers `tree_overload`, `ovl_iterator`, `lkp_iterator`, `ovl_first`, and `lookup_add` abstract chained or nested overload nodes.
- Tree utility APIs such as `mark_use`, `mark_rvalue_use`, `mark_lvalue_use`, `convert_from_reference`, `pointer_offset_expression`, `rs_expr_location`, `build_cplus_array_type`, `complete_type_or_maybe_complain`, `cp_truthvalue_conversion`, and `maybe_constant_value` are the callable semantic entry points exposed here.
- RAII helpers `warning_sentinel`, `iloc_sentinel`, and `releasing_vec` manage temporary compiler state suppression, location overrides, and GC vector lifetime.

## Control Flow
- This file is declarative rather than algorithmic: consumers include it, test tree predicates/macros, access language-specific payloads, and call exported helper functions implemented elsewhere.
- Inline helpers such as `rs_expr_loc_or_loc`, `type_unknown_p`, `type_of_this_parm`, `class_of_this_parm`, `identifier_p`, `gnu_vector_type_p`, `null_node_p`, and `set_implicit_rvalue_p` provide fast-path control flow for common tree queries without requiring a separate translation unit.
- Iterator classes encapsulate traversal flow over overload chains, including nested overload unwrapping and restoration.

## Dependencies
- Direct includes are `rust-system.h`, `coretypes.h`, `tree.h`, `cpplib.h`, and `splay-tree.h`.
- Most declarations depend on GCC core types such as `tree`, `const_tree`, `location_t`, `vec`, `hash_table`, `machine_mode`, and GC annotations like `GTY`.
- The header mirrors many definitions forked from GCC's C and C++ front ends, so downstream code implicitly depends on those ABI/layout expectations remaining aligned.

## Integration Points
- Rust semantic analysis and backend code use these declarations to interpret and manufacture GCC tree nodes consistently with the rest of GCC.
- Constexpr evaluation, type completion, lvalue/rvalue handling, and overload lookup all route through helpers declared here.
- The borrow-checking files in this subset do not include `rust-tree.h` directly, but backend lowering and front-end semantic layers feeding borrow checking rely on the same tree/type system defined here.

## Risks
- The header is large and fork-heavy; drift from upstream GCC structures or flag semantics would be subtle and high impact because many consumers access bitfields and macros directly.
- Many macros assume exact `TREE_CODE` layouts and language flags. Misuse can silently reinterpret unrelated tree nodes.
- Function declarations are duplicated in places such as `rs_build_qualified_type_real` and `cp_fold_maybe_rvalue`; maintenance errors could hide during review.
- Several structures encode dense bitfields and unions, which are fragile under layout changes and easy to misuse across translation units.

## Test/Build Signals
- Build signal is primarily compile-time: nearly every Rust front-end translation unit that manipulates trees depends on this header parsing and matching GCC internals.
- Inline helpers and iterators provide no standalone tests here; regressions would surface as semantic miscompilations, ICEs, or assertion failures in callers.
- The presence of many `extern` declarations and GTY-annotated structures indicates this file is part of the compiler's long-lived ABI surface, so header consistency is itself a critical build signal.
