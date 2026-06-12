# Research: sources/gcc/gcc/cp/lex.cc

## Purpose
`lex.cc` is the C++ front end's lexical-initialization and token-adaptation layer. It initializes reserved words, traits, operator identifiers, pragma handlers, statement-code classification, and module-token filtering. It also hosts several small but central language-support utilities for lookup diagnostics and for attaching C++-specific payloads to GCC tree decl/type nodes.

## Important APIs and Data Structures
- `cxx_init()`: main C++ front-end initialization entry point in this file. It sets up statement classification, reserved words, traits, tree semantics, overloaded-operator metadata, decl processing, keyword-macro warnings, common front-end init, and pragma hooks.
- `init_reswords()`, `init_cp_traits()`, `init_operators()`, `init_cp_pragma()`: staged initialization helpers for keywords, trait names, overloaded operator identifiers, and pragma registration.
- `ovl_op_info`, `ovl_op_mapping`, `ovl_op_alternate`: static tables that map overloaded operator spellings and tree codes to the front end's overloaded-operator identifiers.
- `cp_traits[]`: trait metadata imported from `cp-trait.def`; each row carries the textual trait name, token kind, arity, and whether it applies to types.
- `impl_files` and `impl_file_chain`: linked list used by legacy `#pragma interface` / `#pragma implementation` matching.
- `module_token_filter`: hand-coded coroutine-style state machine that watches preprocessor tokens for `module` / `import` directives and turns them into module preprocessing actions.
- `statement_code_p[MAX_TREE_CODES]`: per-tree-code table marking which GCC tree codes represent statements.
- `conv_type_names`: GC-managed hash table from type nodes to synthetic conversion-operator identifiers used by `make_conv_op_name()`.
- Decl/type helpers: `build_lang_decl_loc`, `retrofit_lang_decl`, `fit_decomposition_lang_decl`, `copy_decl`, `copy_type`, `maybe_add_lang_decl_raw`, `maybe_add_lang_type_raw`.

## Control Flow
- Startup flows through `cxx_init()`. The function first fills `statement_code_p`, switches to `BUILTINS_LOCATION`, then initializes keywords, traits, tree/semantic state, operator metadata, methods, and decl processing.
- If `warn_keyword_macro` is enabled, `cxx_init()` registers keyword names with the preprocessor warning machinery, gated by language mode and feature flags such as modules, contracts, and concepts.
- `c_common_init()` runs after the C++-specific setup; only after that succeeds does `init_cp_pragma()` register the pragma handlers.
- `init_operators()` walks the generated `ovl_op_info` tables backward, interns `operator...` identifiers, handles unary/binary ambiguity, fills `IDENTIFIER_CP_INDEX`, sets identifier kinds, and populates `ovl_op_mapping`.
- The module path is event-driven. `module_token_pre()` converts `cpp_token`s into normalized `(type, keyword, value, loc)` tuples and forwards them to `module_token_lang()`, which dispatches into `module_token_filter::resume()`.
- `module_token_filter::resume()` tracks a small state machine (`idle`, `module_first`, `module_cont`, `module_end`) to accumulate a module or import name, recognize header-unit imports, and call `preprocess_module()` when the directive terminates.
- Pragma handlers route through `parse_strconst_pragma()` and then update file-interface state (`handle_pragma_interface`, `handle_pragma_implementation`) or emit compatibility diagnostics (`handle_pragma_vtable`, `handle_pragma_unit`).
- Lookup errors surface through `unqualified_name_lookup_error()` and `unqualified_fn_lookup_error()`, which diagnose missing names, suggest alternatives, and in local scopes inject an error decl to suppress duplicate diagnostics later in parsing.

## Dependencies
- Core GCC front-end headers: `cp-tree.h`, `stringpool.h`, `langhooks.h`, `gcc-rich-location.h`, `cp-name-hint.h`.
- C-family support: `c-family/c-pragma.h`, `c-family/c-objc.h`.
- Generated/definition data: `operators.def`, `cp-trait.def`.
- Module-related helpers referenced from elsewhere in the C++ front end: `modules_p()`, `get_module()`, `preprocess_module()`, `preprocessed_module()`, `module_state`.
- GCC GC and tree infrastructure for `tree`, `IDENTIFIER_*` macros, `ggc_*` allocation, and decl/type node copying.

## Integration Points
- Parser and semantic initialization depend on `cxx_init()` having run in the required order; the file itself notes that ordering is sensitive.
- The overloaded-operator tables are used broadly by parsing, name lookup, diagnostics, and mangling through shared identifier metadata in `cp-tree.h`.
- Module preprocessing integrates with libcpp token callbacks through `module_token_pre`, `module_token_lang`, and `module_token_cdtor`.
- Legacy `#pragma interface` / `#pragma implementation` feeds file metadata (`c_fileinfo`) that later affects code emission decisions for inline functions and vtables.
- `make_conv_op_name()` creates synthetic conversion-operator identifiers consumed by conversion lookup and diagnostics.
- Decl/type-copy helpers support front-end tree cloning and ensure C++-specific payloads survive duplication.

## Risks
- `cxx_init()` is explicitly order-sensitive; moving substeps without understanding hidden dependencies can break parser state, identifier tagging, or builtins setup.
- `module_token_filter` is a compact manual state machine; subtle token-shape changes around attributes, comments, or future module syntax could misclassify directives.
- The legacy pragma-interface path depends on filename heuristics in `interface_strcmp()` and can be fragile around basename collisions and include ordering.
- Conversion-operator identifiers deliberately live outside the normal identifier hash table. Code assuming all identifiers are globally interned would be wrong here.
- Error-suppression logic that injects local error decls is useful for diagnostics, but it also mutates local binding state after a failed lookup.

## Test/Build Signals
- No standalone tests or build recipes are declared in this file.
- Strong build-time signals are the generated-definition dependencies `operators.def` and `cp-trait.def`; breakage there will surface as compile failures or malformed identifier metadata.
- Module-token logic likely surfaces through C++20 modules test coverage, while pragma behavior and lookup diagnostics are exercised indirectly by front-end parser tests.
- The file uses GCC checking assertions heavily (`gcc_checking_assert`, `gcc_assert`), so checking builds provide stronger validation of identifier-kind and operator-table invariants.
