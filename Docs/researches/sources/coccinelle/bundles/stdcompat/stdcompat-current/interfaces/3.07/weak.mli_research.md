# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/weak.mli
## Purpose
Weak-reference array and functorized weak hash-set snapshot for GC-sensitive caches and canonicalization.

## Important APIs/Data Structures
notable functions: `create`, `length`, `set`, `get`, `get_copy`, `check`, `fill`, `blit`

## Control Flow
The base array API manipulates slots directly (`set`, `get`, `check`, `blit`), while the functorized layer merges or interns values through a hash/equality contract. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `Hashtbl`.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `weak` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Semantics depend on garbage collection timing, so behavior can appear nondeterministic under different runtimes or allocation patterns. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. No later drift is visible inside the listed version slice for this module.
