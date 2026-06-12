# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-pub-restricted-visitor.cc

## Purpose
This implementation validates `pub(restricted)` visibilities by ensuring their restriction paths name ancestor modules rather than descendants or unrelated modules.

## Important APIs/Data Structures
- `module_stack` stores ancestor module `DefId`s during traversal.
- `go(HIR::Crate&)` initializes the stack with the crate module and walks visible items.
- `is_restriction_valid(...)` fetches the resolved `ModuleVisibility` from mappings and checks whether its module appears in `module_stack`.

## Control Flow
- The crate root is pushed first.
- Visiting a module pushes its `DefId`, validates the module item itself, then recursively visits nested visible items before popping.
- Other visible items simply validate their own resolved restriction.
- On failure, the visitor emits a direct error about the restricted path not being an ancestor.

## Dependencies
- Depends on HIR item/visitor types and visibility mappings prepared earlier.

## Integration Points
- Runs after `VisibilityResolver` has resolved every item's `ModuleVisibility`.
- Feeds into the overall privacy resolver before general privacy-use reporting.

## Risks
- Comments note missing handling for `self` and `super`.
- Items without stored visibility are treated as valid/private and skipped.
- It validates only the ancestor relationship, not edition-specific path syntax beyond what earlier resolution encoded.

## Test/Build Signals
- User-visible diagnostics for bad `pub(in path)` usage are the main signal.
- Nested-module test cases should cover ancestor/descendant distinctions.
