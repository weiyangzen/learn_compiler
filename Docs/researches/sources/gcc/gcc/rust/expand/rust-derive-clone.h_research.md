# Research: sources/gcc/gcc/rust/expand/rust-derive-clone.h

## Purpose
Declares the `DeriveClone` visitor used to synthesize a `Clone` impl for Rust AST items that carry `#[derive(Clone)]`. In this subset it is the interface contract for clone derivation, while dispatch into it is handled from [rust-derive.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/rust/expand/rust-derive.cc).

## Important APIs/Data Structures
- `class DeriveClone : DeriveVisitor`: specialized derive visitor for structs, tuple structs, enums, and unions.
- `go(Item&)`: entry point expected to return one generated `Item`.
- `clone_call`, `clone_fn`, `clone_impl`: helpers that imply layered construction of the `Clone::clone` call, the trait method, and the final impl item.
- `variant_match_path`, `clone_enum_identifier`, `clone_enum_tuple`, `clone_enum_struct`: enum-specific pattern/match builders.
- `expanded`: stores the synthesized item before `go` returns it.

## Control Flow
`DeriveVisitor::derive` selects this class for `BuiltinMacro::Clone`, instantiates it with the attribute locus, and calls `go(item)`. The header shows that `go` delegates the item shape to one of the overridden `visit_*` methods, then records a single impl item in `expanded`.

## Dependencies
- Inherits from `rust-derive.h`'s `DeriveVisitor`.
- Uses AST nodes such as `Item`, `Expr`, `AssociatedItem`, `MatchCase`, `PathInExpression`, and enum item forms through the inherited visitor contract.

## Integration Points
- Participates in builtin derive expansion via `ExpandVisitor::expand_inner_items`/`expand_inner_stmts` through `DeriveVisitor::derive`.
- Relies on `DeriveVisitor::setup_impl_generics` and the shared `Builder` to preserve generic parameters and add `Clone` bounds.

## Risks
- The interface suggests full enum destructuring support, but the actual implementation is outside the listed subset, so behavior for unions and edge-case generics cannot be confirmed here.
- The comment notes current use of `Clone::clone` rather than a fully qualified core path, which hints at name-resolution sensitivity.

## Test/Build Signals
There are no local tests or build directives in the header. Observable signals come indirectly from derive expansion: failure to produce an impl would surface as derive-time diagnostics or later type-check failures after `BuiltinMacro::Clone` dispatch.
