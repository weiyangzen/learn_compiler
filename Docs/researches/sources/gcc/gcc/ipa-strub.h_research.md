# Research: sources/gcc/gcc/ipa-strub.h

## Purpose
This header is the narrow interface for GCC's `strub` stack-scrubbing infrastructure at IPA boundaries. It does not implement stack scrubbing itself; it exposes the queries and mutators other middle-end components need in order to respect `strub` calling and type constraints during inlining, attribute validation, and function signature handling.

## Important APIs/Data Structures
`cgraph_node *` is the callgraph-facing unit for inlining and reachability decisions, and `tree` is the front end / middle end representation for declarations and types.

`strub_inlinable_to_p (cgraph_node *callee, cgraph_node *caller)` answers whether stack-scrubbing rules permit inlining a callee into a caller.

`strub_splittable_p (cgraph_node *node)` distinguishes nodes that can still be structurally transformed from nodes that represent a `strub` context and therefore need special treatment.

`strub_watermark_parm (tree fndecl)` locates the watermark parameter that carries `strub` runtime state for a function declaration.

`strub_make_callable (tree fndecl)` mutates a function type or declaration so that call lowering can treat it as callable under the required `strub` ABI.

`strub_validate_fn_attr_parm (tree id)` classifies user-supplied `strub` attribute arguments, including whether they enable or disable the feature and whether the resulting type stays compatible.

`strub_comptypes (tree t1, tree t2)` is a `strub`-aware type compatibility predicate that distinguishes exact compatibility from near compatibility.

## Control Flow
There is no executable control flow in this file. Its role is to centralize the contract that other passes follow:

- attribute parsing and semantic validation call `strub_validate_fn_attr_parm`
- type compatibility checks call `strub_comptypes`
- call or declaration normalization uses `strub_make_callable`
- inlining legality checks query `strub_inlinable_to_p`
- context-sensitive transformations use `strub_splittable_p` and `strub_watermark_parm`

Because the file is declarative, the real control flow lives in its implementation and in the passes that consume these hooks.

## Dependencies
The header depends conceptually on GCC callgraph nodes and tree nodes even though it does not include those headers directly. It is therefore part of the contract between:

- callgraph-based IPA code
- declaration/type processing in the tree middle end
- attribute handling for user-visible `strub` annotations

## Integration Points
The most obvious consumers are the inliner, type comparison paths, and any pass that rewrites function declarations or calls after `strub` attributes have been attached.

`strub_make_callable` and `strub_watermark_parm` bridge semantic attribute state into ABI-relevant declaration form, so they likely sit near function lowering and wrapper generation code.

The compatibility APIs are also an integration point for languages or LTO paths that need to merge, compare, or clone function types without violating `strub` rules.

## Risks
This API carries ABI-sensitive semantics in a very small surface area. Misinterpreting the return convention of `strub_validate_fn_attr_parm` or `strub_comptypes` would be easy because both functions encode multiple states in integer return values rather than separate enums or structs.

The distinction between "not a `strub` context" and "no watermark parameter" is also easy to blur at call sites if callers do not check for null `tree` returns carefully.

Inlining is especially risky because `strub_inlinable_to_p` only speaks to caller/callee compatibility, not to any intervening frames or later transformations.

## Test/Build Signals
This header provides interface-only build signals: if the prototypes drift from their implementations or consumers, GCC will fail at compile or link time.

The comments define concrete behavioral expectations for return values, which makes regression tests around `strub` attributes, inlining legality, and type compatibility the likely validation points. No standalone test harness or diagnostics are implemented in this file itself.
