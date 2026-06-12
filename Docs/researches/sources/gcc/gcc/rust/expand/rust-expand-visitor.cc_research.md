# Research: sources/gcc/gcc/rust/expand/rust-expand-visitor.cc

## Purpose
Implements the main AST macro-expansion pass for this subset. It expands builtin derives, builtin and procedural attributes, expression/type/pattern-position macros, and nested macro-capable containers such as blocks, traits, impls, and modules.

## Important APIs/Data Structures
- `is_builtin(AST::Attribute&)`: identifies builtin attributes via `BuiltinAttributeMappings`.
- `ExpandVisitor::go(AST::Crate&)`: top-level pass entry.
- `expand_inner_items` / `expand_inner_stmts`: in-place expansion for item and statement containers.
- `maybe_expand_expr`, `maybe_expand_type`, `maybe_expand_pattern`: context-aware replacement for macro-invocation placeholders.
- `expand_macro_children(...)`: templated helper that erases original nodes and inserts expansion results from `AST::Fragment`.
- `macro_invoc_expect_id`: guards replacement so expanded nodes match the expected placeholder position.
- Static helpers `builtin_derive_item`, `derive_item`, `expand_item_attribute`, `expand_stmt_attribute`, `expand_tail_expr`.

## Control Flow
The pass starts at the crate and recursively visits macro-capable substructures. For outer attributes, builtin derives are peeled off first: builtin trait derives route through `DeriveVisitor::derive`, while non-builtin derives invoke the proc-macro expander. Non-builtin attributes route through attribute proc-macro expansion. For expressions, types, and patterns, the visitor pushes an expansion context, visits the node, then pulls the pending fragment from `MacroExpander` and reseats the owning pointer if the fragment type matches. Container helpers like `expand_inner_items` and `expand_inner_stmts` mutate vectors in place, erasing the original macro or attributed item and inserting new AST nodes from the fragment.

## Dependencies
- `rust-expand-visitor.h`, `rust-ast-fragment.h`, `rust-hir-map.h`, `rust-item.h`, `rust-proc-macro.h`, `rust-attributes.h`, `rust-ast.h`, `rust-type.h`, `rust-derive.h`.
- Heavy reliance on `MacroExpander`, `Analysis::Mappings`, and AST fragment extraction APIs.

## Integration Points
- Central integration node for builtin derive visitors, builtin macro transcribers, and procedural macro expansion.
- Consumes `AST::Fragment` outputs from builtin macros such as `format_args!`, `include!`, `asm!`, and proc macros.
- Writes derived-node metadata to `Analysis::Mappings`.

## Risks
- In-place vector mutation is complex and relies on careful iterator repair; comments note multiple “TODO: Improve this?” points.
- Several FIXME comments show uncertainty around generic binding expansion, qualified paths, impl-context type expansion, and path resolution for inner attributes.
- `macro_invoc_expect_id` mismatch triggers `rust_internal_error_at`, so stale node IDs can break the pass hard.
- Some node kinds are intentionally no-ops; missing a new AST kind could silently skip needed expansion.

## Test/Build Signals
- Internal errors if a macro expands into the wrong placeholder position.
- Derived nodes are explicitly registered in `Analysis::Mappings`, providing a concrete downstream signal.
- Many comments call out missing tests for generic bindings, qualified paths, and impl type contexts, so those areas are higher-risk despite compiling.
