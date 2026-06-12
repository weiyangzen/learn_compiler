# Research: sources/cmake/Source/cmGeneratorTarget_TransitiveProperty.cxx

## Purpose

This file implements generic transitive property evaluation for generator expressions. It maps build-side properties like `INCLUDE_DIRECTORIES` or `LINK_OPTIONS` to their `INTERFACE_*` counterparts, recursively evaluates those interface properties through the link graph, and supports user-declared custom transitive properties.

## Important APIs And Data Structures

- `BuiltinTransitiveProperties`: static map from build property name to interface property name plus `UseTo` mode.
- `MaybeHaveInterfaceProperty`: memoized fast-path to avoid full recursive evaluation when a property does not appear anywhere in the interface closure.
- `EvaluateInterfaceProperty`: recursively collects this target's property plus dependency interface values.
- `IsTransitiveProperty`: determines whether a property should be treated transitively in the current evaluation context.
- `CustomTransitiveProperty`, `CustomTransitiveProperties`, and `GetCustomTransitiveProperties`: support `TRANSITIVE_COMPILE_PROPERTIES` and `TRANSITIVE_LINK_PROPERTIES`.

## Control Flow

The first stage is cheap existence probing. `MaybeHaveInterfaceProperty` memoizes by `property@config`, checks the target's own property, and otherwise walks link-interface libraries unless head-sensitive conditions force a conservative "maybe".

When actual evaluation is needed, `EvaluateInterfaceProperty` creates a DAG checker for `$<TARGET_PROPERTY:this,prop>` style recursion, evaluates the target's local property with generator-expression support, then recursively visits each linked dependency's interface property and concatenates non-empty list results. Context-sensitive and head-sensitive flags are propagated back to the caller.

`IsTransitiveProperty` resolves built-in mappings first, adjusting semantics for policies CMP0166 and CMP0189. Outside link-library computation, it also consults custom transitive property declarations gathered from the target and its link closure.

## Dependencies

The file depends on generator-expression infrastructure (`cmGenExContext`, `cmGenExEvaluation`, `cmGeneratorExpression`, `cmGeneratorExpressionDAGChecker`, `cmGeneratorExpressionNode`), link items, policies, `cmList`, `cmStringAlgorithms`, and target-level caches declared in `cmGeneratorTarget`.

## Integration Points

- Used by generator-expression evaluation for `$<TARGET_PROPERTY:...>` on transitive properties.
- Shares link-interface traversal with the link computation code.
- Custom transitive property maps are consumed indirectly by any property-evaluation path that asks whether a property is transitive.

## Risks

- Recursive property evaluation is cycle-prone; correctness depends on DAG-checker handling of self-reference and already-seen states.
- Policy-sensitive behavior around `LINK_LIBRARIES`, `LINK_OPTIONS`, `LINK_DEPENDS`, and `LINK_DIRECTORIES` can change which properties propagate and under which usage mode.
- Existence memoization is conservative when head-sensitive conditions appear, which can trade precision for safety.

## Test/Build Signals

- Regression cases should cover recursive interface property chains, self-reference suppression, custom transitive property declarations, and policy-gated behavior under CMP0166 and CMP0189.
- Context-sensitive and head-sensitive flags are externally meaningful because they affect caching and second-pass evaluation elsewhere.
- Built-in property mappings provide a finite matrix of compile-usage versus link-usage cases that generator tests can enumerate.
