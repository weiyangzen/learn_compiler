# Research: sources/gcc/gcc/rust/parse/rust-parse-impl.hxx

## Purpose
This file is the main implementation body for the templated Rust parser. It contains the bulk of grammar handling for crates, items, generics, macros, modules, types, impls, traits, statements, and statement-or-expression disambiguation. In practice, it is the parser’s execution core, with the smaller `impl-utils` and `impl-ttree` shards acting as helpers.

## Important APIs/Data Structures
- Entry and top-level flow:
  - `parse_crate()`
  - `parse_items()`
  - `parse_item(bool called_from_statement)`
  - `parse_vis_item(AST::AttrVec outer_attrs)`
- Macro and token-tree related parsing:
  - `skip_generics_right_angle()`
  - `is_macro_rules_def()`
  - `parse_macro_rules_def()`
  - `parse_decl_macro_def()`
- Item and declaration parsers:
  - `parse_module()`, `parse_extern_crate()`, `parse_use_decl()`, `parse_function()`, `parse_type_alias()`, `parse_struct()`, `parse_enum()`, `parse_union()`, `parse_const_item()`, `parse_static_item()`, `parse_trait()`, `parse_impl()`, `parse_extern_block()`
- Generic and bound machinery:
  - `parse_generic_params_in_angles()`, `parse_generic_param()`, `parse_lifetime_params*()`, `parse_type_params*()`, `parse_where_clause*()`, `parse_type_param_bounds*()`, `parse_trait_bound()`, `parse_lifetime_bounds*()`
- Statement and type parsing:
  - `parse_stmt()`, `parse_let_stmt()`, `parse_expr_stmt()`, `parse_stmt_or_expr()`
  - `parse_type()`, `parse_type_no_bounds()`, `parse_reference_type()`, `parse_raw_pointer_type()`, `parse_slice_or_array_type()`, `parse_bare_function_type()`
- Core data structures visible from this file:
  - `AST::Crate`, `AST::Item` hierarchy, `AST::Visibility`, `AST::WhereClause`, `AST::GenericParam`, `AST::Type`, `AST::Stmt`, `AST::MatchArm`, `AST::LoopLabel`
  - `tl::expected<..., Parse::Error::...>` for many parser results
  - `ParseRestrictions` for context-sensitive statement parsing

## Control Flow
The high-level flow starts in `parse_crate()`: parse inner attributes, parse items until EOF, then emit all accumulated errors before creating `AST::Crate`. `parse_items()` is a simple EOF loop around `parse_item(false)`.

`parse_item()` is the first major dispatcher. It parses outer attributes, inspects the next token, and routes to visibility-aware items, macro invocations, `macro_rules!` handling, or an error path. `parse_vis_item()` then performs a second-stage dispatch after `parse_visibility()`, using one or more lookahead tokens to disambiguate `extern`, `const`, `unsafe`, `async`, weak keywords like `union`, and function-like forms.

From there the file follows a repeated pattern: parse required leading keyword or delimiter, parse optional generic/where/attribute structures, branch on lookahead for ambiguous productions, and build the corresponding AST node. `parse_module()` is representative: it handles both external modules ending in `;` and inline modules inside `{}`, managing nested module path state via `InlineModuleStackScope`.

Type parsing is another central control path. `parse_type()` performs a token-led dispatch across never types, arrays/slices, qualified paths, inferred types, pointer/reference forms, lifetime-led trait objects, path-or-macro ambiguity, parenthesized/tuple types, `for`-prefixed bare function types, and other Rust-specific type starters. Supporting helpers split difficult cases such as tuple versus parenthesized types and bounded versus unbounded type forms.

Statement parsing uses explicit special cases. `parse_stmt()` first handles empty statements, then attributes, then item-like prefixes such as `let`, visibility keywords, and unsafe blocks before falling back to expression-statement parsing. `parse_stmt_or_expr()` repeats part of this logic to resolve the Rust block tail ambiguity between a statement and a value-producing expression.

## Dependencies
- Direct includes in this file: `expected.h`, `rust-ast.h`, `rust-common.h`, `rust-expr.h`, `rust-item.h`, `rust-parse.h`, `rust-token.h`, `rust-diagnostics.h`, `rust-dir-owner.h`, `rust-keyword-values.h`, `rust-edition.h`, `rust-parse-error.h`, and `optional.h`.
- It depends heavily on parser-side services exposed by `rust-parse.h`: lexer access, error accumulation, edition queries, inline-module tracking, and many parser routines declared elsewhere in the same class.
- It consumes helpers from the other listed files:
  - delimiter checks from `rust-parse-utils.h`
  - token consumption and recovery from `rust-parse-impl-utils.hxx`
  - token-tree parsing from `rust-parse-impl-ttree.hxx`
  - module-path extraction from `rust-parse.cc`
- It relies on token ids, weak keyword strings, diagnostics, and AST constructors from GCC Rust frontend infrastructure.

## Integration Points
This file is the main integration point between the lexer stream and the Rust AST. It feeds nearly every major AST category, records parser diagnostics through `add_error()`, uses edition information for syntax gating such as `async fn`, and participates in module loading via `extract_module_path()` plus `InlineModuleStackScope`. It also interfaces with macro infrastructure through `parse_macro_rules_def()`, declarative macro parsing, and token-tree parsing.

The implementation style shows that the parser is not isolated from the rest of the frontend. It encodes semantic-era constraints early in a few places, such as edition checks and follow-up validation comments that note some forms will be accepted here and rejected later by AST validation passes.

## Risks
- The file is very large and centralized, which increases the chance of subtle regressions when changing shared dispatch points like `parse_item()`, `parse_vis_item()`, `parse_stmt()`, or `parse_type()`.
- There are many explicit TODO/FIXME comments and several “hack” paths, especially around generic right-angle splitting, weak-keyword `union`, statement disambiguation, and Pratt-parsing limitations.
- Error recovery is uneven. Some routines call structured skip helpers, while others immediately return null after partial consumption, so resynchronization quality depends heavily on the specific grammar branch.
- Lookahead-driven ambiguity resolution is widespread. Changes in tokenization or keyword handling can affect multiple unrelated productions.
- The parser intentionally accepts some syntax that later validation is expected to reject, which can blur the boundary between parse correctness and later semantic cleanup.

## Test/Build Signals
There are no test cases in this file, but several strong build signals are visible:
- This is header-only template implementation code and must be included rather than separately compiled.
- The file carries GCC-version compatibility comments, including an old GCC 5/7 workaround and explicit return-style handling.
- Diagnostics are accumulated and emitted at crate parse completion, so parser tests likely need to inspect both AST shape and delayed error emission.
- The file contains edition-specific behavior (`Rust 2015` rejecting `async fn`) and platform-sensitive module-path behavior through its use of `extract_module_path()`, both of which are natural regression points.
