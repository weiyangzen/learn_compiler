# Research: sources/gcc/gcc/rust/expand/rust-derive.h

## Purpose
Defines the abstract base visitor for builtin derive expansion. It constrains builtin derives to aggregate item kinds and provides common state and generic-impl synthesis utilities.

## Important APIs/Data Structures
- `class DeriveVisitor : public AST::ASTVisitor`: base for all builtin derive visitors.
- `static derive(...)`: top-level builtin derive entry.
- `Builder builder` and `location_t loc`: shared code-generation context.
- `struct ImplGenerics`: packages the generated `self_type` and impl generic parameters.
- `setup_impl_generics(...)`: reusable generic cloning/bound injection helper.
- Pure virtual hooks `visit_struct`, `visit_tuple`, `visit_enum`, `visit_union`.

## Control Flow
The class seals every AST visitor override except the four aggregate hooks. That forces subclasses to derive implementations only for structs, tuple structs, enums, and unions. The static `derive` method lives in the paired `.cc`, while `setup_impl_generics` constructs the impl target type and parameter list reused across all derive generators.

## Dependencies
- `rust-ast-full.h`, `rust-ast-visitor.h`, `rust-ast-builder.h`, and `rust-macro-builtins.h`.
- Depends on nearly the full AST surface because it subclasses the generic AST visitor and overrides every node type.

## Integration Points
- Every builtin derive visitor in this subset inherits from this class.
- `ExpandVisitor` relies on the static `derive` entry to expand builtin `#[derive]` attributes.

## Risks
- The large sealed visitor surface is brittle: adding a new AST node kind may require updating this file to keep the “only aggregates are legal” invariant intact.
- Because the base stores a mutable builder and location, subclasses implicitly share construction conventions; inconsistent builder usage can create subtle differences across derives.

## Test/Build Signals
The strongest signal in this header is structural: only four aggregate hooks are overridable. Miscompiles typically surface as internal assertions in subclass `go` methods or as malformed generated AST after `setup_impl_generics`.
