# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-generic-param.cc

## Purpose
`rust-hir-generic-param.cc` implements the non-inline behavior for generic-parameter HIR nodes declared in `rust-hir-generic-param.h`. In this subset it covers base `GenericParam` construction plus stringification, deep-copy, and visitor stubs for `LifetimeParam` and `ConstGenericParam`.

## Important APIs/Data Structures
The base constructor `GenericParam::GenericParam` stores `Analysis::NodeMapping` and the `GenericKind` discriminator. `LifetimeParam` stores a `Lifetime`, optional lifetime bounds, outer attributes, and `location_t`. Its key APIs are `to_debug_string`, `to_string`, copy construction, and copy assignment. `ConstGenericParam` stores a name, owned `Type`, optional owned default `Expr`, and location; its implementation provides deep-copy logic plus debug/plain string renderers.

The deep-copy behavior is significant: `ConstGenericParam` clones `type` and `default_expression`, while `LifetimeParam` copies value-like members directly. `accept_vis` is implemented only for `ConstGenericParam` here, and the body is currently empty.

## Control Flow
Runtime control flow is straightforward and data formatting oriented. `LifetimeParam::to_debug_string` and `to_string` build strings by first emitting outer attributes and then appending lifetime bounds with `:` and ` + ` separators. `ConstGenericParam::to_debug_string` similarly emits outer attributes, then renders `const name: type`, optionally followed by `= default_expression`. The copy constructors and assignment operators branch on optional owned children before cloning.

The main ownership flow is constructor input -> member storage -> clone/string rendering. There is no complex algorithm, but there is repeated conditional logic around optional/default members.

## Dependencies
The implementation includes only `rust-hir-generic-param.h`, which itself pulls in visitable and bound-related types. Through those declarations, this file depends on `Analysis::NodeMapping`, `Lifetime`, `Type`, `Expr`, `AST::AttrVec`, and `location_t`. Stringification also depends on attribute and child-node `as_string`/`to_string` methods.

## Integration Points
This file is the executable counterpart to the generic-parameter declarations used from item/type/function HIR nodes. `TypeParam` is declared elsewhere, but `LifetimeParam` and `ConstGenericParam` defined here are part of the same `GenericParam` polymorphic family. Their `to_string` output is likely consumed by diagnostics or debug dumping, while their clone behavior supports HIR duplication during transformations or wrapper node copying.

## Risks
There is at least one visible correctness hazard: `ConstGenericParam::to_string` accumulates outer attributes but then overwrites the accumulated string with `result = "const ..."`, which discards previously appended attributes. That makes the plain renderer inconsistent with the debug renderer and with the apparent intent. The empty `ConstGenericParam::accept_vis` is another risk because a caller may assume visitor traversal exists when it currently does nothing.

Copy-assignment operators also overwrite member state without any explicit self-assignment guard or clear separation between value-like and owned members; that is acceptable in practice here, but correctness depends on all child clone methods being reliable.

## Test/Build Signals
The file has no tests in the listed subset. Build health is signaled by successful compilation of straightforward constructors, clone paths, and string renderers. The presence of deep-copy logic and an empty visitor body suggests that unit-level behavioral coverage would be valuable, but no evidence of such tests appears in this file.
