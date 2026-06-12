# Research: sources/gcc/gcc/rust/ast/rust-cond-compilation.h

## Purpose
`rust-cond-compilation.h` defines the AST-side representation of conditional-compilation predicates and attribute wrappers. It provides the object model behind `cfg` and `cfg_attr` handling before or during attribute normalization.

## Important APIs/Data Structures
`ConfigurationPredicate` is the abstract base with cloning and visitor support. Concrete predicate nodes are `ConfigurationOption` for name or name-value checks, `ConfigurationAll` for conjunction, `ConfigurationAny` for disjunction, and `ConfigurationNot` for negation.

The header also defines `CfgAttribute`, `CfgAttrAttribute`, and the simple container structs `ConfigurationPredicateList` and `CfgAttrs`. The classes own predicates via `std::unique_ptr`, and copy operations are implemented by cloning to preserve polymorphic ownership.

## Control Flow
The header mostly declares representation, but it implies the evaluation flow used elsewhere. Parser code or attribute conversion code constructs predicate trees. Later visitor-based or direct consumers traverse them through `accept_vis()` and clone them when attributes are copied or rewritten.

`ConfigurationAll` and `ConfigurationAny` store vectors of child predicates, so evaluation or transformation is structurally recursive. `ConfigurationNot` wraps exactly one nested predicate.

## Dependencies
The file includes only `rust-ast.h`, meaning it is layered directly on top of the general AST infrastructure and reuses `Identifier`, `Attribute`, and `ASTVisitor` rather than defining an independent subsystem.

## Integration Points
This representation is conceptually consumed by attribute parsing and `cfg` checking logic. In the current subset, comments indicate a partially transitional design: `Attribute` still has dedicated `cfg` helpers, and this header suggests a future tighter integration where configuration predicates might become a specialized `AttrInput`.

That makes the file important as an architectural marker even if some of the active evaluation code currently lives elsewhere.

## Risks
The comments explicitly call out design debt. `CfgAttribute` and `CfgAttrAttribute` duplicate concepts that could instead live inside `Attribute`, which means the current structure risks divergence between stored predicate trees and the attribute/meta-item pipeline that actually evaluates `cfg`.

The API surface is also declaration-only here, so missing visitor implementations or inconsistent parser wiring can compile while leaving the representation effectively unused.

## Test/Build Signals
Meaningful validation requires tests for `cfg`, `cfg_attr`, nested `all/any/not` predicates, and copy/clone behavior when attributes are duplicated. Since this file declares only structure, build success mainly confirms ownership and method signatures, not semantic correctness.

The comments are themselves a signal: they document that this area is not fully normalized yet, so regressions are likely to appear as integration mismatches rather than isolated compile failures.
