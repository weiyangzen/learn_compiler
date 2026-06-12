# Research: sources/gcc/gcc/objc/objc-act.h

## Purpose
`objc-act.h` is the central public declaration header for the GCC Objective-C front end. It defines the language-hook entry points implemented elsewhere, exposes the shared global state used by parsing and runtime-lowering code, and encodes Objective-C-specific tree layout conventions through macros over GCC `tree` nodes.

## Important APIs/data structures
- Language hook declarations: `objc_init`, `objc_printable_name`, `objc_gimplify_expr`, `objc_common_init_ts`, `objc_get_sarif_source_language`, and `objc_common_register_features`.
- Property representation macros over `PROPERTY_DECL`, including `PROPERTY_NAME`, getter/setter selectors, readonly/non-atomic/dynamic flags, assign semantics, optional/class bits, and nullability enum values.
- Objective-C type/class/protocol macros over GCC tree nodes: `CLASS_NAME`, `CLASS_SUPER_NAME`, `CLASS_IVARS`, `CLASS_PROTOCOL_LIST`, `PROTOCOL_*`, `TYPE_OBJC_INFO`, `TYPE_OBJC_INTERFACE`, `TYPE_OBJC_PROTOCOL_LIST`, and typed-object predicates such as `TYPED_OBJECT`, `IS_ID`, `IS_CLASS`, `IS_SUPER`.
- Global method-prototype hash support via `hashed_attribute`, `hashed_entry`, and `SIZEHASHTABLE`.
- Implementation tracking via `struct imp_entry`, plus global `imp_list`, `imp_count`, `cat_count`, and `objc_ivar_visibility`.
- `enum objc_tree_index` plus `objc_global_trees[OCTI_MAX]`, which provide the global symbol table for frontend/runtime declarations, templates, selector/class string pools, exception helpers, and property helpers.
- `enum string_section` partitions string uniquing into class names, method/ivar names, method/ivar type encodings, and property name/attribute strings.
- Exception parse/lowering state lives in `struct objc_try_context`, which stores try/catch/finally statement trees, source locations, temporary decls, and catch sequencing state.
- Inline helpers: `lookup_category`, `ivar_list_length`, and `is_ivar`.

## Control flow
This header does not execute control flow itself beyond the inline helpers, but it defines the control contracts used throughout the frontend:
- Parsing and semantic analysis populate tree nodes following the macro conventions here.
- Runtime backends consume `imp_list`, `objc_global_trees`, selector/class/protocol chains, and `objc_try_context` to lower Objective-C constructs into runtime-specific trees.
- Inline helpers support common traversals: category lookup walks `CLASS_CATEGORY_LIST`, ivar counting filters `FIELD_DECL`s, and `is_ivar` scans declaration chains by identifier.

## Dependencies
- Depends on GCC core tree infrastructure and language-specific `struct lang_type` layout, even though the core headers are included by translation units rather than here.
- Assumes Objective-C and Objective-C++ backends share these declarations, with some macros explicitly documented as override points in `objcp-decl.h`.
- Uses GCC garbage-collected container annotations (`GTY`) and vector types (`vec<tree, va_gc>`).

## Integration points
- Included by `objc-lang.cc`, `objc-encoding.cc`, and both runtime ABI implementation files in this work item.
- `objc_global_trees` indices tie directly to declarations created by runtime initialization code in the GNU and NeXT ABI source files.
- Property macros are consumed by `objc-encoding.cc` when generating Objective-C 2 property attribute strings.
- `struct objc_try_context` is filled and consumed by both runtime ABI implementations when lowering `@try/@catch/@finally`.

## Risks
- The file relies heavily on positional tree-slot conventions; any mismatch between producer and consumer code causes silent semantic corruption rather than local type errors.
- Many macros reinterpret generic GCC fields such as `decl_common.size`, `align`, or `size_unit`; this is efficient but fragile against upstream tree layout changes.
- Large global shared state (`objc_global_trees`, `imp_list`, selector/class chains) increases coupling between parser, semantic analysis, and runtime emission.
- The header documents some technical debt explicitly, such as overloaded integer flags and Objective-C-specific globals that should be replaced by explicit function parameters.

## Test/build signals
- There are no tests or build scripts in this header.
- Build signal comes from its inclusion breadth: syntax or layout mistakes here would break compilation across Objective-C frontend, encoding, and runtime emission units.
- GTY annotations and inline helpers indicate it participates in GCC garbage collection and generated gtype support, so header changes likely require successful GCC frontend rebuild and gtype regeneration paths.
