# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/list.mli
## Purpose
Immutable list-processing snapshot for traversal, construction, filtering, partitioning, folding, and ordering.

## Important APIs/Data Structures
notable functions: `length`, `hd`, `tl`, `nth`, `rev`, `append`, `rev_append`, `concat`, `flatten`, `iter`, `map`, `rev_map`

## Control Flow
The interface exposes classic structural recursion patterns. Callers typically compose traversal helpers (`iter`, `map`, `fold_left`, `fold_right`) and ordering helpers (`sort`, `stable_sort`, `merge`) over immutable lists. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends mainly on the OCaml core type system and any implementation module that realizes the declared surface.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `list` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Performance depends on allocation and recursion depth, and users must distinguish left vs right folds and non-tail-recursive operations. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. No later drift is visible inside the listed version slice for this module.
