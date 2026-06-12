# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/arrayLabels.mli
## Purpose
Labeled-argument mirror of the Array interface, preserving the same mutable array semantics while exposing keyworded parameters that later compatibility wrappers can re-export.

## Important APIs/Data Structures
notable functions: `length`, `get`, `set`, `make`, `create`, `init`, `make_matrix`, `create_matrix`, `append`, `concat`, `sub`, `copy`

## Control Flow
The observable flow matches `Array`: allocation first, then indexed reads or writes, followed by iteration/fold/sort passes that process elements in order. Labels mainly affect call sites, not algorithmic behavior. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `%array_length`, runtime primitive `%array_safe_get`, runtime primitive `%array_safe_set`, runtime primitive `caml_make_vect`, runtime primitive `%array_unsafe_get`, runtime primitive `%array_unsafe_set`.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `arrayLabels` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Version mismatches around primitive bindings and later helper additions can break generated wrappers, and the mutable API still carries the usual out-of-bounds and aliasing hazards. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.10` is text-identical to `3.09` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
