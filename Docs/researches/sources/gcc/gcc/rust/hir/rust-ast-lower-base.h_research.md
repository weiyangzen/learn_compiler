# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-base.h

## Purpose
This header declares the common visitor base and helper surface for all AST-to-HIR lowering passes in gccrs.

## Important APIs/Data Structures
`ItemWrapper` normalizes `HIR::Item` and `HIR::TraitItem` so outer-attribute checks can operate on either. `ASTLoweringBase` derives from `AST::ASTVisitor` and declares a very broad set of `visit` overrides covering AST expressions, items, patterns, statements, types, macro nodes, builtin macro nodes, and parameters. Its protected helpers include ID/mapping-oriented lowering routines like `lower_lifetime`, `lower_generic_args`, `lower_self`, `lower_qualifiers`, `lower_range_pattern_bound`, `lower_literal`, `lower_extern_block`, and `lower_macro_definition`.

## Control Flow
Derived lowerers override only the AST node families they own and inherit the common helper methods plus the default/fatal visitors implemented in the `.cc` file. The base constructor binds references to `Analysis::Mappings` and builtin-attribute mappings so every derived lowering pass shares the same compiler-global mapping tables.

## Dependencies
The header includes broad AST/HIR declarations, builtin AST nodes, attributes, expressions, and system support, reflecting its role as a shared foundation for all lowering code.

## Integration Points
Every specialized lowering class in this subset inherits from `ASTLoweringBase`, including expression, item, pattern, statement, extern-item, impl-item, enum-item, block, and struct-field lowerers. The helper APIs are the stable internal contract that keeps these passes consistent about IDs, attributes, and semantic checks.

## Risks
Because the base class declares almost every `visit` in the AST, drift between AST evolution and lowering support will show up here first. The interface is intentionally large, so accidental omission in derived classes can fall back to base behavior and trigger fatal errors.

## Test/Build Signals
Build-time coverage comes from all lowering users. Any new AST node or builtin macro node generally requires updating this header and its implementation, so compiler breakage or pure-virtual mismatches are useful early signals.
