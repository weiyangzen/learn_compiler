# Research: sources/gcc/gcc/rust/ast/rust-ast.cc

## Purpose
`rust-ast.cc` is the main implementation unit for the Rust frontend AST base layer. It supplies out-of-line behavior for many node classes declared in `rust-ast.h`, especially stringification, visitor dispatch, attribute parsing and `cfg` evaluation, crate/module file loading, and cloning helpers that would be too large or too virtual-call-heavy to inline.

## Important APIs/Data Structures
`SingleASTNode` implements tagged storage for one AST payload at a time and provides copy, assignment, visitor dispatch, error checks, and ownership-taking helpers. `Crate` implements top-level formatting plus injection helpers for synthetic `extern crate` items and inner attributes.

`Attribute`, `AttrInputMetaItemContainer`, `MetaItem*`, and `DelimTokenTree` form the attribute/meta-item subsystem. Key APIs are `Attribute::parse_attr_to_meta_item()`, `Attribute::check_cfg_predicate()`, `Attribute::separate_cfg_attrs()`, `DelimTokenTree::parse_to_meta_item()`, and the local `AttributeParser` methods that turn token streams into meta-item trees.

`Module::process_file_path()` and `Module::load_items()` implement module file discovery and parsing. The file also defines visitor entrypoints for a large set of AST node classes via `accept_vis()`, plus specialized AST nodes declared in `rust-builtin-ast-nodes.h` such as `FormatArgs` and `OffsetOf`.

## Control Flow
Attribute handling follows a staged pipeline. Raw attribute token trees can be converted into meta-item form by `parse_attr_to_meta_item()`, then evaluated through `check_cfg_predicate()` and expanded into ordinary attributes through `separate_cfg_attrs()`. `AttributeParser` is the local recursive-descent helper that drives this conversion from token streams to `MetaItemInner` objects.

Module loading also follows a clear pipeline. `Module::process_file_path()` resolves an explicit `#[path]` override or derives a filesystem path from the module name and directory ownership context; `Module::load_items()` lexes and parses the target file into items once the path has been established.

For most AST node classes, runtime behavior is intentionally thin: `as_string()` produces debug-oriented reconstructions, and `accept_vis()` forwards the node to an `ASTVisitor`. This file centralizes those repetitive but essential dispatch points.

## Dependencies
This file depends directly on `rust-ast.h`, `rust-ast-full.h`, `rust-ast-visitor.h`, `rust-builtin-ast-nodes.h`, `rust-common.h`, `rust-diagnostics.h`, `rust-lex.h`, `rust-macro.h`, `rust-macro-invoc-lexer.h`, `rust-operators.h`, `rust-parse.h`, `rust-session-manager.h`, and `rust-dir-owner.h`. Those dependencies show that the AST layer is not purely structural; it already knows about parsing, macro token handling, diagnostics, session state, and filesystem-backed module loading.

## Integration Points
Everything built on the Rust AST depends on this file for stable behavior. Parsers rely on it for attribute/meta-item normalization. Conditional-compilation logic uses the `check_cfg_predicate()` implementations here. Module expansion uses the file-path and item-loading logic. Visitor-based passes depend on the generated `accept_vis()` implementations. Builtin macro lowering and later analyses rely on `FormatArgs` and `OffsetOf` support defined here.

## Risks
The file is a concentration point for many unrelated concerns: formatting, visitor dispatch, attribute parsing, `cfg` semantics, and file loading. Changes here can create broad regressions.

`Module::process_file_path()` and `Module::load_items()` combine AST state with filesystem behavior, so incorrect path handling or directory ownership assumptions can misload modules. The attribute parser and `cfg` predicates are also fragile because malformed token trees, unknown attributes, or partially parsed meta items can shift diagnostics or stripping behavior. Extensive `rust_assert` usage means some invariants fail hard in debug-style builds instead of recovering gracefully.

## Test/Build Signals
The file is large, central, and heavy on virtual dispatch, cloning, and parser-style logic, so compile success is only a weak signal. Useful validation signals are successful frontend builds of crates using `#[cfg]`, `#[cfg_attr]`, module `#[path]` attributes, macro attributes, `format_args!`, and `offset_of!`.

There are no local unit tests in this file. The main built-in self-checks are `rust_assert`, `rust_unreachable`, and diagnostics such as `rust_error_at` and `rust_sorry_at`, which indicate expected invariant and feature-boundary failures rather than exhaustive verification.
