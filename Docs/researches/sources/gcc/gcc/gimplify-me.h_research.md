# Research: sources/gcc/gcc/gimplify-me.h

## Purpose

`gimplify-me.h` is the public interface for the middle-end regimplification helpers implemented in `gimplify-me.cc`. It exposes a narrow API for forcing arbitrary `tree` expressions into legal GIMPLE operand form and for repairing mutated statements so later GCC passes can continue assuming GIMPLE invariants.

## Important APIs/data structures

- `typedef bool (*gimple_predicate)(tree);` is the central customization point. Callers provide a predicate describing what shape the resulting expression must satisfy.
- `force_gimple_operand_1(tree, gimple_seq *, gimple_predicate, tree)` is the most general conversion API.
- `force_gimple_operand(tree, gimple_seq *, bool, tree)` is the convenience wrapper choosing between "simple value" and "general RHS" legalization.
- `force_gimple_operand_gsi_1(gimple_stmt_iterator *, tree, gimple_predicate, tree, bool, enum gsi_iterator_update)` combines legalization with direct statement-sequence insertion at an iterator.
- `force_gimple_operand_gsi(gimple_stmt_iterator *, tree, bool, tree, bool, enum gsi_iterator_update)` is the simplified iterator-based wrapper.
- `gimple_regimplify_operands(gimple *, gimple_stmt_iterator *)` repairs an existing GIMPLE statement in place.
- The header depends on externally defined GCC types rather than defining its own storage classes: `tree`, `gimple_seq`, `gimple_stmt_iterator`, `gimple`, and `enum gsi_iterator_update`.

## Control flow

The header itself contains no implementation logic. Its control-flow significance is in how it partitions usage:

- Callers that only need a legalized expression and a detached sequence use `force_gimple_operand_1` or `force_gimple_operand`.
- Callers that are already editing a statement stream use the `_gsi_` entry points so generated code is inserted immediately at the requested iterator position.
- Callers that have modified an existing statement rather than building a new expression use `gimple_regimplify_operands` to restore GIMPLE legality in place.

## Dependencies

- The header is guarded by `#ifndef GCC_GIMPLIFY_ME_H` / `#define GCC_GIMPLIFY_ME_H`.
- It assumes prior visibility of GCC core IR types from including translation units. There are no direct `#include` directives here, so include ordering matters.
- Its declarations are tightly coupled to services defined in `gimplify-me.cc`, the generic gimplifier, and GIMPLE iterator infrastructure.

## Integration points

- Middle-end passes include this header when they synthesize trees during optimization and need to re-enter the GIMPLE world safely.
- Because the interface is small and focused, it forms a stable handoff boundary between transformation passes and the implementation details of regimplification.
- The declaration of `gimple_predicate` allows callers to tailor legalization requirements to context-specific operand rules without exposing the underlying lowering algorithm.

## Risks

- The header deliberately omits includes for the types it names. That keeps it lightweight, but makes it sensitive to include-order breakage and implicit dependency assumptions.
- The API surface is compact but semantically loaded. The `bool simple` and `bool before` parameters in wrapper functions are easy to misuse if the caller does not already understand the exact operand and insertion semantics.
- `gimple_predicate` is only a shape contract. Callers can provide predicates that are syntactically compatible with the interface but semantically wrong for the target statement class.

## Test/build signals

- There are no inline assertions or tests in this header; validation comes from the implementation and from downstream GCC invariant checking.
- The split between general and convenience entry points suggests the maintainers expect broad reuse across many passes, which raises the importance of compile-time stability for these declarations.
