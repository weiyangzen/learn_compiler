# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-attrs.h

## Purpose
Defines two lightweight mixin classes used throughout the HIR tree to attach Rust attributes to nodes. It centralizes storage for outer and inner attribute vectors.

## Important APIs/Data Structures
- `class WithOuterAttrs`
  - protected `AST::AttrVec outer_attrs`
  - mutable getter `AST::AttrVec& get_outer_attrs()`
  - const getter `const AST::AttrVec& get_outer_attrs() const`
  - constructor taking ownership of an `AST::AttrVec`
- `class WithInnerAttrs`
  - protected `AST::AttrVec inner_attrs`
  - value-returning getter `AST::AttrVec get_inner_attrs() const`
  - constructor taking ownership of an `AST::AttrVec`
- Both use `AST::AttrVec` from the AST layer rather than defining a HIR-specific attribute representation.

## Control Flow
- There is no algorithmic control flow; these are storage mixins inherited by concrete HIR nodes.
- Construction is move-based, so attribute vectors are typically transferred from lowering into the HIR node once.
- Consumers read attributes later through the accessors; outer attributes can be modified in place via the non-const getter, while inner attributes are returned by value.

## Dependencies
- Depends only on `rust-ast.h` for `AST::AttrVec` and `AST::Attribute`.

## Integration Points
- Used by many expression/item node classes and by the HIR dumper, which explicitly reads inner and outer attributes when serializing nodes.
- Attribute-preserving lowering code in files like `rust-ast-lower.cc` and `rust-ast-lower-type.cc` populates these mixins on creation.
- Because the HIR reuses AST attribute objects, later phases can inspect attributes without re-parsing or re-encoding them.

## Risks
- `WithInnerAttrs::get_inner_attrs()` returns by value, which copies the attribute vector; that is convenient for safety but potentially less efficient on hot paths.
- The asymmetry between mutable outer-attr access and copy-returning inner-attr access can surprise maintainers and lead to inconsistent mutation patterns.
- Since the HIR stores AST-layer attribute objects directly, changes to AST attribute representation propagate into the HIR tree ABI.

## Test/Build Signals
- Build signal is small but central: any change to `AST::AttrVec` or attribute semantics touches many HIR node constructors through these mixins.
- Dumping and textual diagnostics are natural validation points because those subsystems read these accessors directly.
- Good tests should confirm attributes survive lowering on both nodes that carry outer attrs and nodes that own inner attrs, such as blocks and arrays.
