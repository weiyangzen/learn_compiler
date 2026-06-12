# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/array.mli
## Purpose
Snapshot of the core mutable array API for this OCaml version, covering indexed access, construction, slicing, iteration, and ordering helpers.

## Important APIs/Data Structures
notable functions: `length`, `get`, `set`, `make`, `create`, `init`, `make_matrix`, `create_matrix`, `append`, `concat`, `sub`, `copy`

## Control Flow
Control flow is caller-owned but centered on sequential index traversal. Constructors allocate storage first; traversal helpers such as `iter`, `map`, `fold_left`, `fold_right`, and sort routines drive predictable left-to-right passes over elements. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `%array_length`, runtime primitive `%array_safe_get`, runtime primitive `%array_safe_set`, runtime primitive `caml_make_vect`, runtime primitive `%array_unsafe_get`, runtime primitive `%array_unsafe_set`.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `array` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
The mutable interface means aliasing and bounds errors are the main behavioral risks. Compatibility code also has to account for runtime-primitive renames and the presence of `fast_sort` in later snapshots. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.10` is text-identical to `3.09` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
