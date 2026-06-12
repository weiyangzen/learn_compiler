# Research: sources/gcc/gcc/c/c-objc-common.cc

## Purpose
`c-objc-common.cc` implements language hooks and diagnostics support shared by the C and Objective-C frontends. It covers `__has_feature` registration, common initialization, type pretty-printing for diagnostics, type compatibility and alias hooks, and several small hook answers about linkage, variability, attributes, and DWARF emission.

## Important APIs/data structures
- Feature-registration support:
  - `struct c_feature_info { const char *ident; const int *enable_flag; }`
  - `static const c_feature_info c_feature_table[]`
  - `void c_register_features()`
- Common hook implementations:
  - `bool c_missing_noreturn_ok_p(tree decl)`
  - `bool c_warn_unused_global_decl(const_tree decl)`
  - `bool c_objc_common_init(void)`
  - `int c_types_compatible_p(tree x, tree y)`
  - `bool c_var_mod_p(tree x, tree fn)`
  - `alias_set_type c_get_alias_set(tree t)`
  - `int c_type_dwarf_attribute(const_tree type, int attr)`
- Diagnostics/printing support:
  - `static tree get_aka_type(tree type)`
  - `static void print_type(c_pretty_printer *, tree, bool *, const char *)`
  - `static bool c_tree_printer(pretty_printer *, text_info *, const char *, ...)`
  - `void c_initialize_diagnostics(diagnostics::context *)`
  - `pp_markup::element_quoted_type::print_type(...)`
  - `range_label_for_type_mismatch::get_text(...)`
- Small hook answers:
  - `bool has_c_linkage(const_tree)`
  - `int maybe_adjust_arg_pos_for_attribute(const_tree)`
  - `bool instantiation_dependent_expression_p(tree)`

## Control flow
The file splits into several coherent areas.

Feature registration:
1. `c_register_features` iterates the static feature table.
2. For each entry it computes whether the feature is enabled based on the pointed-to language-mode flag, or unconditionally if the pointer is null.
3. It forwards the feature name and enabled state to `c_common_register_feature`.

Initialization and policy hooks:
- `c_objc_common_init` first calls `c_init_decl_processing()` and then returns the result of `c_common_init()`.
- `c_missing_noreturn_ok_p` permits missing `noreturn` only for `main`, with hosted-mode or integer-return-type checks.
- `c_warn_unused_global_decl` suppresses unused-global warnings for inline functions and system-header declarations.

Type canonicalization and printing:
1. `get_aka_type` recursively strips typedef layering when that would improve diagnostics, but avoids unhelpful rewrites for tagged record/union/enum types whose names already communicate the type.
2. It preserves qualifiers and, for most types, rebuilds qualified/attributed variants after choosing the display target.
3. `print_type` prints the user-facing type name, asks `get_aka_type` for an alternate form, and appends `{aka ...}` only when the alternate pretty-printed text actually differs.
4. The pretty-printer logic preserves quoting and optional highlight coloring.

Diagnostic formatting:
1. `c_initialize_diagnostics` installs a `c_pretty_printer`, applies common diagnostic defaults, and registers `c_tree_printer` as the `%`-specifier decoder.
2. `c_tree_printer` consumes a `tree` argument for most specifiers, optionally sets the locus, and prints decls/functions/types/expressions/qualifiers according to `%D`, `%F`, `%T`, `%E`, `%V`, and `%v`.
3. `range_label_for_type_mismatch::get_text` reuses `print_type` to produce text labels for range annotations.

Hook helpers:
- `c_types_compatible_p` defers to `comptypes` after stripping to main variants.
- `c_var_mod_p` and `c_get_alias_set` forward to shared C-family helpers.
- `c_type_dwarf_attribute` only currently adds `DW_AT_export_symbols` for anonymous records/unions.

## Dependencies
- C frontend trees and semantics from `c-tree.h`.
- Shared pretty-printing from `c-family/c-pretty-print.h`, `tree-pretty-print.h`, `tree-pretty-print-markup.h`, and `gimple-pretty-print.h`.
- Shared type mismatch and feature registration support from `c-family/c-type-mismatch.h`.
- String pool, attribute, and DWARF definitions from `stringpool.h`, `attribs.h`, and `dwarf2.h`.
- Language hooks from `langhooks.h`.
- Common initialization and typing helpers such as `c_common_init`, `c_common_get_alias_set`, `c_type_variably_modified_p`, and `comptypes`.

## Integration points
- Both `c-lang.cc` and the Objective-C frontend consume these shared hook implementations through `c-objc-common.h`.
- Diagnostic emission throughout the C/ObjC frontends depends on `c_initialize_diagnostics`, `c_tree_printer`, and the type-printing helpers to render trees in user-facing form.
- `__has_feature` / `__has_extension` queries rely on `c_register_features` populating the feature table at startup.
- Type mismatch diagnostics use `range_label_for_type_mismatch::get_text`.
- Debug info generation consults `c_type_dwarf_attribute`.
- Frontend semantic code asks `c_types_compatible_p`, `c_missing_noreturn_ok_p`, `c_warn_unused_global_decl`, and `c_var_mod_p` through the generic hook layer.

## Risks
- `get_aka_type` is recursive and rebuilds tree types; incorrect handling of qualifiers, attributes, or canonical types could create misleading diagnostics or even ICEs, which the tagged-type special case explicitly tries to avoid.
- `c_tree_printer` assumes certain `tree` shapes for format specifiers and directly accesses `DECL_SOURCE_LOCATION`; malformed calls from diagnostics code could misplace locations.
- The feature table is manually synchronized with language-mode flags, so adding a new feature requires explicit registration here or `__has_feature` will lag actual language support.
- `has_c_linkage` always returns true, which is correct for these frontends but easy to forget if shared callers start expecting C++-style nuances.

## Test/build signals
- Build signal includes successful compilation against GCC’s diagnostics, tree, and hook APIs.
- Behavioral coverage should include:
  - `__has_feature` results in different `-std=` modes
  - diagnostics that print `%D/%E/%F/%T/%V/%v`
  - type mismatch diagnostics showing `{aka ...}` only when useful
  - warnings for unused globals and missing `noreturn`
  - DWARF output for anonymous record/union cases
- There are no file-local selftests, so confidence depends on frontend diagnostics and debug-info test suites.
