# Research: sources/gcc/gcc/rust/expand/rust-cfg-strip.h

## Purpose
Declares the AST visitor used for conditional-compilation stripping and the helper function that expands `cfg_attr` attributes.

## Important APIs/data structures
- Free function `expand_cfg_attrs(AST::AttrVec &attrs)`.
- `class CfgStrip : public AST::DefaultASTVisitor`.
- Constructor `CfgStrip(const ExpansionCfg &expansion_cfg)` captures the session-specific expansion policy.
- `fails_cfg_with_expand(AST::AttrVec&) const` is the core predicate helper.
- A large set of `visit(...)` overrides covers crate/items/exprs/patterns/types where cfg stripping can matter.
- Specialized helpers handle strip-capable child lists and syntax-sensitive positions.
- Template `maybe_strip_pointer_allow_strip` provides the generic erase-if-marked loop for pointer-owning AST vectors.

## Control flow
The interface shows a mutate-in-place visitor:
- call `go(AST::Crate&)`;
- recurse through AST;
- mark or erase disabled nodes;
- validate required child positions when stripped children are not allowed.

## Dependencies
- AST visitor and node definitions.
- item declarations.
- forward-declared `ExpansionCfg`.

## Integration points
- Intended for the expansion pipeline before lowering.
- The helper and visitor split lets callers expand attrs independently if needed, though the normal path is through `CfgStrip`.

## Risks
- The very wide override surface makes the class expensive to maintain as AST evolves.
- Much of the correctness is encoded in per-node policy choices rather than one central legality table.

## Test/build signals
- The header points to broad syntax-coverage tests: each overridden node kind is a candidate for cfg attribute placement behavior.
