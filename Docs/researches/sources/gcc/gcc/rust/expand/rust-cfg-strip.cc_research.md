# Research: sources/gcc/gcc/rust/expand/rust-cfg-strip.cc

## Purpose
Implements AST-time conditional compilation stripping for Rust-GCC. It expands `cfg_attr`, evaluates `cfg`/`test` predicates against the session expansion configuration, marks AST nodes for stripping when predicates fail, erases nodes where syntax permits, and reports errors when stripping would violate grammar invariants.

## Important APIs/data structures
- `expand_cfg_attrs(AST::AttrVec&)` rewrites `cfg_attr` into concrete attributes or removes it entirely.
- `CfgStrip::fails_cfg_with_expand(AST::AttrVec&) const` evaluates whether any attribute set forces the owning node to be stripped.
- `CfgStrip::go(AST::Crate&)` starts the visitor over the crate.
- Helper mutators:
  - `maybe_strip_struct_fields`
  - `maybe_strip_struct_expr_fields`
  - `maybe_strip_tuple_fields`
  - `maybe_strip_function_params`
  - `maybe_strip_generic_args`
  - `maybe_strip_qualified_path_type`
  - `maybe_strip_closure_params`
  - `maybe_strip_where_clause`
  - template `maybe_strip_pointer_allow_strip`
- `expansion_cfg.should_test` couples stripping behavior to the active test-expansion mode.
- The implementation relies heavily on `is_marked_for_strip()`, `mark_for_strip()`, and container erasure on AST nodes.

## Control flow
The file is a very large AST visitor with a repeated pattern:
- expand outer/inner `cfg_attr`s for the current node;
- call `fails_cfg_with_expand`;
- if the whole node may legally disappear, mark it for strip and return;
- otherwise recurse into children and either:
  - erase child nodes from vectors where the Rust grammar allows omission;
  - or emit `rust_error_at` if a child was stripped from a syntactically required position.

Key top-level flow:
- `visit(AST::Crate)` expands crate attrs, may strip the entire crate, visits children, then erases marked items from `crate.items`.
- `visit(AST::Module)`, `visit(AST::Trait)`, `visit(AST::ExternBlock)`, `visit(AST::Enum)`, impl visitors, block visitors, and many list-bearing expressions use `maybe_strip_pointer_allow_strip` or specialized helpers to remove optional children after recursive visitation.
- Expression visitors distinguish between positions where top-level subexpressions may be fully omitted (for example tuple elements, call arguments, block statements, match arms) and positions where removal would break syntax (for example assignment operands, struct paths, return expressions, required types, required patterns).
- `visit(AST::MatchExpr)` is a good representative integration point: the whole match can be stripped by attrs, inner attrs are processed, the scrutinee must remain, whole match arms can be erased by arm attrs, but patterns/guards/case expressions in surviving arms may not be stripped outright.
- Type and pattern visitors generally allow recursive expansion but reject stripping of required child types/patterns.

## Dependencies
- AST full node definitions and visitor interfaces.
- session/config support from `rust-session-manager.h`.
- attribute name constants from `rust-attribute-values.h`.
- macro expansion utilities from `rust-macro-expand.h`.
- many AST node methods for strip marking and child mutation.

## Integration points
- Runs early, on AST before HIR lowering and before most semantic analysis.
- Consumes `Session` configuration and `ExpansionCfg`, so command-line/build settings directly shape which syntax survives.
- Prepares later passes by normalizing away disabled code and by materializing `cfg_attr` into ordinary attrs.
- Coordinates with AST node APIs that support in-place erasure, marking, and optional tails/bases/rest markers.

## Risks
- The file is large and repetitive, so semantic drift between similar node visitors is likely.
- There are visible copy/paste artifacts in the source (for example duplicated helper bodies in the captured sections), raising maintenance risk.
- Many comments acknowledge ambiguity in Rust’s grammar/attribute-placement rules; some stripping policy is based on assumptions rather than a finalized spec interpretation.
- Numerous places error instead of recovering when a required child gets stripped, meaning malformed `cfg` placement becomes a hard front-end error.
- Macro token trees are mostly not stripped; integration with macro expansion is intentionally limited.

## Test/build signals
- Strong test anchors are the repeated `cannot strip ... in this position` diagnostics across expressions, types, paths, and patterns.
- Regression tests should cover:
  - `cfg_attr` recursive expansion;
  - crate/item/module stripping;
  - allowed child erasure in fields/params/args/arms/statements;
  - illegal stripping in required operands/types/patterns;
  - `#[test]` suppression through `expansion_cfg.should_test`;
  - extern crate loading when an `ExternCrate` survives stripping.
- Because this pass mutates AST containers in place, parser/expander integration tests should validate both syntax preservation and child-order stability after erasure.
